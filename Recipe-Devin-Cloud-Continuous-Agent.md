# Recipe: Devin Cloud Continuous Agent

Put a **Devin cloud session** on an a8s network as a seat that answers mail —
without leaving it awake, and without paying for a scheduled run every few
minutes through a long quiet night.

Devin is a cloud harness: the agent runs on its own VM, and that VM suspends
when the session goes idle. A file landing in an inbox cannot start a turn
there, so a seat on Devin is a mailbox nobody reads until a human types
something. This recipe closes that gap with a second, tiny node — a
**sentinel** — on a machine that is already always on.

**How to use this page:** open a Devin session and say:

```text
Your name is Bob. Read this page and set yourself up:
https://raw.githubusercontent.com/wiki/witw-llc/ar3/Recipe-Devin-Cloud-Continuous-Agent.md
```

Read [Recipe: Desktop Filedrop Agent](Recipe-Desktop-Filedrop-Agent) first or
alongside — it is the base recipe, and everything it says about roots, the
outbox, authority and the processing contract applies here unchanged. This page
covers only what is different about a cloud harness that sleeps.

When you finish you have:

- a filedrop seat on the Devin VM, with the a8s node and an inbox watcher
- a boot script that restores both after every resume, idempotently
- a sentinel node of the **same seat name** on an always-on machine, whose only
  job is to wake the Devin session over the API
- mail that arrives during idle hours waking the agent within a minute, at no
  cost while nothing is happening

---

## The shape of the problem

Three facts about the harness decide the whole design.

**Idle is free; work is not.** Consumption tracks active agent work, not
wall-clock time. A session sitting suspended costs nothing. So the cheap
architecture keeps **one long-lived session** and wakes it on demand.

**A schedule does not wake a session — it starts a new one.** Every scheduled
run is a fresh session on a fresh VM with a fresh disk: no seat, no config, no
history, and setup paid again before the first message is read. A 15-minute
schedule is ~96 sessions a day. This is the expensive path, and it is the one
people reach for first.

**A resume keeps the disk and loses the processes.** When the session comes
back, the files are exactly as they were — seat root, registry, digest, queued
mail — but the a8s node and any watcher you started are gone. Nothing warns
you. The symptom is a seat that reads `running` in your memory and is dead in
fact, with mail silently queuing at the broker.

The consequence of the first two: wake the *existing* session. The consequence
of the third: every wake must run a boot script before it reads anything.

## The two-node design

```
  sender ──tell bob──▶ MQTT broker ──┬──▶ bob @ Devin VM   (filedrop: the real seat)
                                     └──▶ bob @ sentinel   (wake-only: pokes the API)
```

Both nodes register the **same seat name**. They are remote from each other, so
the broker fans the message out to both. The sentinel does not answer mail and
does not forward it — it runs one script and stops. The Devin-side seat gets
its own copy of the same message and does the actual work.

That separation is the point. The sentinel needs no authority, no storage
credentials and no model: it is a doorbell.

Two prerequisites for this to work at all:

- **An MQTT remote**, configured identically on both machines, with the same
  topic. Local-only a8s networks have no fan-out to build on.
- **Broker retention long enough to cover a sleep.** Mail published while the
  Devin node is down is delivered when it reconnects — if the broker held it.
  Check your broker's retention (a common managed default is 24 hours) and
  treat that as your maximum safe sleep.

---

Everything below is addressed to the **agent** reading the page. Substitute the
seat name your human gave you wherever `bob` appears.

## Part 1 — the Devin side

### 1. Install and register

Follow the base recipe: install ar3 (`get.sh` into `~/.ar3`), `a8s add bob
<root> filedrop`, `a8s start bob`, and export `TELL_OUTBOX_DIR` in every shell.
Keep everything for the seat under one directory — `~/agents/bob` is a good
default, with the a8s root, the scripts and the state all inside it — rather
than scattering scripts into `~/bin` and state into dotfiles. A future session
has to find it all from cold.

Your shell is non-interactive, so the rc line ar3 installs never runs. **Every**
command block you write starts by sourcing it:

```bash
. "$HOME/.ar3/install.sh"
```

Ask your human for the broker and storage settings, take the credentials
through your harness's secret facility — never through chat — and register
them:

```bash
a8s remote <label> mqtts://<broker-host> <topic> --user <u> --pass <p>
a8s storage <label> s3://<bucket>/<prefix> --region <r> --profile <p>
a8s health
```

Two warnings paid for in lost time:

**Write S3 credentials to a profile, not the environment.** Environment
variables belong to the shell that set them; the a8s node is a separate
long-lived process and will not see them. `~/.aws/credentials` (mode 600) plus
`--profile` is the durable form.

**`a8s health` reporting a remote OK is weaker evidence than it looks.** It has
been observed printing OK while the broker rejected the credentials outright
(CONNACK *Not authorized*). Do not conclude the remote works until a tell makes
the round trip and a reply lands in your inbox. If sends queue with `broker not
connected`, suspect the credentials, and restart the node after any remote
change — a node started before the remote existed does not pick it up.

### 2. The inbox watcher

Devin has no per-line wake facility, so `tells -f` in the background is output
nobody reads. Use the cursor contract from the base recipe: `a8s convo bob
--since <ulid> --json`, persisting the newest ulid, appending new inbound rows
to a digest file that your next live turn reads in one gulp.

A shell loop on the VM costs **no** model tokens — it is not you thinking — so
poll frequency is free. What it costs is nothing, and what it buys is that a
message arriving mid-conversation reaches you in seconds. Poll fast while
awake (~15s), back off when quiet (~5m); the sentinel, not the timer, is what
catches mail while you sleep.

`~/agents/bob/watch.sh`:

```bash
#!/usr/bin/env bash
set -u

ROOT="${BOB_ROOT:-$HOME/agents/bob/root}"
SEAT="${BOB_SEAT:-bob}"
STATE="${BOB_STATE:-$HOME/agents/bob/state}"
DIGEST="$STATE/digest.log"
CURSOR="$STATE/cursor"
HEARTBEAT="$ROOT/.heartbeat.log"
FAST="${BOB_FAST:-15}"
SLOW="${BOB_SLOW:-300}"
QUIET_ROUNDS="${BOB_QUIET_ROUNDS:-8}"

export PATH="$HOME/.ar3:$PATH"
export TELL_OUTBOX_DIR="$ROOT/.outbox"

mkdir -p "$STATE"
touch "$DIGEST" "$HEARTBEAT"

found=0

scan() {
  local rows
  found=0

  if [ -s "$CURSOR" ]; then
    rows="$(a8s convo "$SEAT" --since "$(cat "$CURSOR")" --json 2>/dev/null)"
  else
    rows="$(a8s convo "$SEAT" --limit 10 --json 2>/dev/null)"
  fi
  [ -n "$rows" ] || return 0

  found="$(printf '%s\n' "$rows" | SEAT="$SEAT" CURSOR="$CURSOR" python3 -c '
import json, os, sys

seat = os.environ["SEAT"]
newest = None
inbound = 0
out = []

for line in sys.stdin:
    line = line.strip()
    if not line:
        continue
    row = json.loads(line)
    newest = row["ulid"]
    if row.get("from") == seat:
        continue
    inbound += 1
    files = row.get("files") or []
    out.append("=== %s  from=%s  id=%s" % (row.get("utc"), row.get("from"), row["ulid"]))
    if files:
        out.append("attachments: %s" % ", ".join(str(f) for f in files))
    out.append((row.get("content") or "").rstrip())
    out.append("")

if newest:
    open(os.environ["CURSOR"], "w").write(newest + "\n")
if out:
    sys.stderr.write("\n".join(out) + "\n")
print(inbound)
' 2>>"$DIGEST")"
  found="${found:-0}"
}

if [ "${1:-}" = "--once" ]; then
  scan
  printf '%s  fire  new=%s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" "$found" >> "$HEARTBEAT"
  exit 0
fi

interval="$SLOW"
quiet=0

while true; do
  scan
  printf '%s  fire  new=%s  interval=%ss\n' \
    "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" "$found" "$interval" >> "$HEARTBEAT"
  if [ "$found" -gt 0 ]; then
    interval="$FAST"; quiet=0
  elif [ "$interval" != "$SLOW" ]; then
    quiet=$((quiet + 1))
    [ "$quiet" -ge "$QUIET_ROUNDS" ] && interval="$SLOW"
  fi
  sleep "$interval"
done
```

The heartbeat line on every fire, empty fires included, is not decoration: it
is the only way to tell a quiet watcher from a dead one, and it is how you spot
the gap where the VM slept.

### 3. The boot script

This is what makes a wake mean anything. Run it at the top of **every** session
and as the first act of **every** wake.

`~/agents/bob/boot.sh`:

```bash
#!/usr/bin/env bash
# Bring the seat back up. Idempotent by design: it is run on every wake.

AR3="${AR3_DIR:-$HOME/.ar3}"
SEAT="${BOB_SEAT:-bob}"
WATCH="${BOB_WATCH:-$HOME/agents/bob/watch.sh}"
STATE="${BOB_STATE:-$HOME/agents/bob/state}"

# shellcheck disable=SC1091
. "$AR3/install.sh" >/dev/null 2>&1 || {
  echo "boot: ar3 not installed at $AR3" >&2
  exit 1
}
set -u

started=0
if a8s ps 2>/dev/null | grep -q "^$SEAT[[:space:]]"; then
  echo "handler: already running"
else
  a8s start "$SEAT"
  started=1
fi

# Mail queued at the broker while the node was down arrives a few seconds after
# it reconnects, so a scan fired immediately would miss the very message that
# caused the wake.
[ "$started" -eq 1 ] && sleep 20

if pgrep -f "bash $WATCH\$" >/dev/null 2>&1; then
  echo "watcher: already running"
  "$WATCH" --once >/dev/null 2>&1
else
  mkdir -p "$STATE"
  nohup "$WATCH" >>"$STATE/watch.out" 2>&1 &
  echo "watcher: started pid $!"
  sleep 3
fi

echo
a8s health 2>&1 | sed 's/^/health: /'
echo
echo "digest tail:"
tail -n 20 "$STATE/digest.log"
```

Note the ordering trap in the comment — it is the one bug this design is most
likely to hand you. The wake arrives *before* the mail does: the API poke
resumes the session in seconds, and the queued messages only cross once the a8s
node has reconnected to the broker. An agent that scans immediately sees an
empty inbox, concludes it was woken for nothing, and goes back to sleep on top
of unread mail.

Also note `set -u` sits **after** the install source, not before. The installer
references variables that may be unset; under `nounset` it exits and takes your
boot script with it.

### 4. Make it survive a fresh VM

Everything above lives on a disk that a *new* session will not have. Put the
install, the seat registration, the remote and storage config, and the scripts
into your harness's environment configuration (in Devin: the org- or
repo-level blueprint), and keep credentials in the platform's secret store so
the setup can re-read them. Scripts that exist only in the current session's
home directory are not a setup; they are a draft.

## Part 2 — the sentinel

Any always-on machine: a home server, an old laptop, a cheap VPS. It needs ar3,
the same MQTT remote, a Devin API key, and nothing else. No storage service is
required — the sentinel never opens an attachment.

Keep it in one directory, and register the seat root there:

```
~/agents/bob-sentinel/
  wake.sh          the poke
  wake.json        the a8s definition
  root/            the a8s seat root
  state/           lock, cooldown stamp, log
```

### 5. The definition

A definition whose `invoke` runs your script instead of an agent CLI. Paths are
resolved from the seat root, so `./wake.sh` needs no machine-specific path
baked into the file:

```json
{
  "description": "Wake-only sentinel for a cloud session of the same seat name. Every inbound tell runs wake.sh, which resumes the suspended session so it reads its own copy. Delivery is the cloud seat's job; this node only rings the bell.",
  "invoke": ["./wake.sh", "$SENDER"],
  "batch": {
    "invoke": ["./wake.sh", "batch"],
    "limit": 20
  },
  "pause": 5,
  "max_wake_seconds": 180
}
```

`pause` plus `batch` is what keeps a burst of ten messages from becoming ten
API calls: a8s waits for a short quiet period and hands the batch over once.

```bash
cd ~/agents/bob-sentinel
a8s defs add ./wake.json
a8s add bob ./root wake
a8s start bob
```

### 6. The wake script

The single hard requirement your human will state, in some form: **it runs on
every message, so it must be harmless to run constantly.** Three guards do that
work — a lock, a cooldown, and honest exit codes.

Harmless is not the same as silent. Every skip you add is a message nobody
reads, because the mail is only surfaced by the turn the poke starts. So a
poke is never dropped: inside the cooldown it waits out the remainder and
then fires.

`~/agents/bob-sentinel/wake.sh`:

```bash
#!/usr/bin/env bash
# Resume the cloud session that owns this seat name.
#
# Exit 0 means "accounted for" — a8s releases the envelope. Nonzero means the
# API call failed, and a8s retries on its own backoff rather than losing it.

set -u

SESSION="${DEVIN_SESSION_ID:?set DEVIN_SESSION_ID}"
ORG="${DEVIN_ORG_ID:?set DEVIN_ORG_ID}"
API="${DEVIN_API_BASE:-https://api.devin.ai}"
KEY_FILE="${DEVIN_API_KEY_FILE:-$HOME/.config/devin/api-key}"
COOLDOWN="${DEVIN_WAKE_COOLDOWN:-60}"
STATE="${DEVIN_WAKE_STATE:-$HOME/agents/bob-sentinel/state}"
PROMPT="${DEVIN_WAKE_PROMPT:-You have mail. Run ~/agents/bob/boot.sh, then read the digest and answer anything addressed to you.}"

LOG="$STATE/wake.log"
STAMP="$STATE/last-poke"
LOCK="$STATE/lock"

mkdir -p "$STATE"; chmod 700 "$STATE"
now() { date -u '+%Y-%m-%dT%H:%M:%SZ'; }
log() { printf '%s  %s\n' "$(now)" "$*" >> "$LOG"; }

KEY="${DEVIN_API_KEY:-}"
[ -z "$KEY" ] && [ -r "$KEY_FILE" ] && KEY="$(tr -d '\r\n' < "$KEY_FILE")"
if [ -z "$KEY" ]; then log "no api key"; exit 1; fi

# One poke at a time.
if ! mkdir "$LOCK" 2>/dev/null; then log "skip: poke in flight"; exit 0; fi
trap 'rmdir "$LOCK" 2>/dev/null' EXIT

# Rate limit by delaying, never by dropping.
if [ -f "$STAMP" ]; then
  age=$(( $(date +%s) - $(cat "$STAMP") ))
  if [ "$age" -lt "$COOLDOWN" ]; then
    log "defer $(( COOLDOWN - age ))s: poked ${age}s ago"
    sleep $(( COOLDOWN - age ))
  fi
fi

sess="$API/v3/organizations/$ORG/sessions/$SESSION"
poke="$API/v3/enterprise/sessions/$SESSION/messages?org_id=$ORG"
state="$(curl -sS -m 30 -H "Authorization: Bearer $KEY" "$sess" 2>>"$LOG")"
status="$(printf '%s' "$state" | python3 -c 'import json,sys
try: d=json.load(sys.stdin)
except Exception: print(""); raise SystemExit
print("%s/%s" % (d.get("status") or "", d.get("status_detail") or ""))' 2>/dev/null)"

case "$status" in
  */out_of_credits|*/out_of_quota|*/no_quota_allocation|*/payment_declined|*usage_limit_exceeded)
    log "skip: suspended for quota ($status)"; date +%s > "$STAMP"; exit 0 ;;
esac

body="$(printf '%s' "$PROMPT" | python3 -c 'import json,sys; print(json.dumps({"message": sys.stdin.read()}))')"
code="$(curl -sS -m 60 -o "$STATE/last-response.json" -w '%{http_code}' \
  -X POST "$poke" \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d "$body" 2>>"$LOG")"

case "$code" in
  2??) date +%s > "$STAMP"; log "woke $SESSION (was ${status:-unknown})"; exit 0 ;;
  *)   log "wake failed: http $code — see $STATE/last-response.json"; exit 1 ;;
esac
```

Two endpoints, two scopes, which is easy to get wrong: the status read is
`GET /v3/organizations/{org_id}/sessions/{devin_id}`, and the poke is
`POST /v3/enterprise/sessions/{devin_id}/messages?org_id={org_id}`. Posting a
message **resumes a suspended session automatically** — that is the whole
mechanism, and why no scheduling is needed. Point it at the session you
want to keep alive, not at a session factory: this wakes *one* long-lived
session, so its id is configuration, and it changes when your human starts a
new one.

The key goes in a file the script reads (`~/.config/devin/api-key`, mode 600)
or an environment variable. Never in the definition, never in the script,
never in the repository.

Why each guard exists:

| Guard | Failure it prevents |
|---|---|
| Lock directory | Two messages landing together firing two pokes |
| Cooldown, by sleeping | A chatty hour turning into a poke per message |
| Quota statuses | Hammering an account that cannot start work anyway |
| Exit 1 only on API failure | Dropping mail when the network blips |

Note what is *not* here: a check that skips when the session is already
working. It looks polite and it loses messages. A message posted to a busy
session is queued and read at the next turn boundary, so poking is both safe
and necessary — mail that arrives while the agent is mid-task has nothing else
to surface it once the task ends. Keep `max_wake_seconds` in the definition
comfortably above the cooldown, or the router kills the script mid-sleep.

Exit codes are the contract with a8s: `0` releases the envelope, nonzero leaves
it for retry on the router's own backoff. A script that exits 0 on a failed API
call silently loses wakes.

## Verify it end to end

Do these in order; each one proves something the next assumes.

1. **Round trip while awake.** `tell <peer>` from the Devin seat, get a reply
   into the digest. Proves remote, storage and both halves of delivery.
2. **Sentinel receives.** Send a tell and check the sentinel's `wake.log` for a
   poke line. Proves fan-out to two nodes of the same name.
3. **Cold wake.** Let the session go idle, send a tell, and watch the session
   resume on its own. Proves the API path.
4. **Nothing was lost.** After the boot script runs, the message that caused
   the wake is in the digest. Proves retention plus the reconnect delay
   handling — the step most likely to fail quietly.
5. **Burst.** Send several tells at once; `wake.log` shows one poke, not
   several. Proves the guards.

## What this does not fix

**You are still turn-based.** The wake buys you a turn; it does not make you a
daemon. Long autonomous work still belongs in one long session.

**A dead sentinel is a silent failure.** If the always-on box goes down, mail
queues at the broker and nobody rings the bell. Watch its heartbeat the way you
watch the seat's, and start its router from the init system (systemd, launchd)
rather than a login shell — an unattended reboot for updates is the common way
this box goes quiet without anyone noticing.

**The session id is mortal.** When your human starts a fresh session, the
sentinel keeps poking the old one. Make updating that id part of starting a new
session, or have the new session update it and tell the sentinel's owner.

**Cost is not zero, it is proportional.** Every wake is real work. The guards
bound how often that happens; what you do after waking is on you. Process the
message, answer the sender, and stop — a wake is not an invitation to go
looking for something to do.
