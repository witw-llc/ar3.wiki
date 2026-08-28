# Running the suite on Windows

Windows works. It is not the platform most of this was written on, so a few
things bite in a specific order, and every one of them has a short answer.

Read the first two sections before anything else. They cover the two problems
that account for most Windows friction: the Python you get is not always the
Python you think, and the file that runs is not always the file you typed.

Everything here assumes **0.1.78 or newer**. Check with:

```powershell
ar3 --version
```

---

## 1. Python: the Microsoft Store alias is the usual culprit

Windows ships stub programs called *app execution aliases* at
`%LOCALAPPDATA%\Microsoft\WindowsApps\python.exe` and `python3.exe`. They are
not Python. They open the Microsoft Store and exit non-zero. `WindowsApps` sits
early on `PATH`, so a machine with a perfectly good python.org install can still
have `python3` resolve to a stub.

This is worth knowing even though the shims now handle it: they try `python3`,
then `python`, then `py -3`, and **each candidate has to actually run** before
it is accepted. A stub fails the probe and the next candidate is tried. Before
0.1.78 the shim took the first name that merely *resolved*, ran the stub, and
exited 49.

Check what you have:

```powershell
python --version
python3 --version
py -3 --version
```

A real install answers with a version. A stub either opens the Store or prints
nothing useful.

If you want the aliases gone — and it makes everything on this machine less
surprising, not just this suite:

> Settings → Apps → Advanced app settings → App execution aliases → turn off
> **python.exe** and **python3.exe**

Or install Python from [python.org](https://www.python.org/downloads/windows/)
with **Add python.exe to PATH** checked, which puts a real interpreter ahead of
the stubs.

One thing python.org's installer does *not* do: it installs `python.exe` and no
`python3.exe`. Anything of your own that hardcodes `python3` will fail on this
machine. In your own engine and agent definitions, write `$PYTHON` instead —
the router expands it to the interpreter already running, so it never probes
`PATH` at all.

## 2. Three files, one command name

Each top-level command ships three ways, and which one runs depends on the
shell you are standing in:

| shell | what runs | notes |
| --- | --- | --- |
| PowerShell | usually `tell.ps1` | see the caveat below |
| `cmd.exe` | `tell.cmd` | see the newline trap below |
| Git Bash / WSL | `tell` | the extensionless polyglot |

**PowerShell is the recommended shell on Windows**, because the `.ps1` path
avoids the one real trap left, described next.

One caveat worth stating rather than hiding: which file PowerShell picks for a
bare `tell` depends on its command-precedence rules and on your `PATHEXT`, and
that is environment-specific rather than a guarantee. If it matters to you —
and it does if you are scripting — check once:

```powershell
Get-Command tell -All | Select-Object Name, CommandType, Source
```

The first row is what runs. If it is not the `.ps1`, call `tell.ps1` explicitly.

If you are calling the suite from your own script or from another program, be
aware that Windows' `CreateProcess` appends only `.exe` to a bare program name.
It never finds a `.cmd` on its own. This is also why npm-installed CLIs — codex,
opencode, cursor, which all arrive as `.cmd` shims — used to be found and then
fail to launch. Fixed in 0.1.78; mentioned here because your own code can hit it.

## 3. The newline trap in `cmd.exe`

This one is open, and it is the reason to prefer PowerShell.

`cmd.exe` treats a raw newline as the end of the command. When a `.cmd` file is
launched, Windows hands the whole command line over as one string, and
everything after the first newline is discarded — inside quotes or not, with no
warning and an exit code of zero.

So this, from `cmd.exe`, sends only the first line, silently drops any
attachment named on a later line, and reports success:

```cmd
tell bob "Here you go.<newline>FILE: report.md"
```

**What to do instead.** Any one of these is safe:

```powershell
# PowerShell — no cmd.exe involved at all
tell bob "line one`nline two"
```

```cmd
rem cmd.exe — put the body on stdin, where nothing parses it
type body.md | tell bob
tell bob - < body.md
```

```cmd
rem attachments are a flag, not part of the body
tell bob --file report.md "Here you go."
```

Bodies on stdin are the better habit everywhere, not only on Windows: the shell
never gets a chance to expand `$HOME`, `%USERPROFILE%`, backticks or anything
else that happens to be inside your message.

## 4. Sending a message body

`tell` reads a body three ways, and the difference matters when a script calls
it:

- **`tell bob -`** reads standard input for as long as that takes. Use this
  when you are redirecting a file or a heredoc. It is the explicit form and it
  never times out, because you asked for it.
- **`tell bob`** at an interactive prompt reads what you type and ends at
  Ctrl-Z then Enter on Windows (Ctrl-D elsewhere).
- **`something | tell bob`** works with no dash. A pipe that produces nothing
  fails after about two seconds and tells you to use `-`, rather than waiting
  forever.

That last rule exists because an agent harness holds its child's standard input
open without ever writing to it. A `tell` that forgot its message used to sit
there indefinitely while the sender believed it had been delivered.

## 5. If you upgraded, re-run the install

Before 0.1.78, every command in the suite **reported success on Windows no
matter what happened**. The `.cmd` shims ended with `exit /b %ERRORLEVEL%`
inside a parenthesised block, and `cmd.exe` expands a whole block's variables
before the block runs — so the value returned was the one from before the
command ran. A failing command exited 0, `&&` chains continued past failures,
and anything reading the exit code was told everything was fine.

Updating the repository fixes the repository. It does **not** fix a copy already
installed at `%USERPROFILE%\.ar3`. If you installed with `get.sh`, update that
install too:

```bash
ar3 update
```

Then confirm the exit code is real:

```powershell
a8s definitely-not-a-command
echo $LASTEXITCODE     # must not be 0
```

## 6. Running the test suites

Each suite builds and reuses its own virtual environment. On Windows that venv
puts the interpreter in `Scripts\`, not `bin/`, and the runners now pick the
layout by looking for the directory rather than by asking the OS — Git Bash
looks POSIX enough that asking gives the wrong answer.

From Git Bash, at the repository root:

```bash
apps/a8s/tests/run
apps/r4t/tests/run
apps/ar3/tests/run
cd apps/k7e && tests/run
```

Use the suite's own `tests/run`, not a hand-built `pytest` invocation. The
runner deselects model-backed tests and sets the environment those suites
expect; a hand-built run reports failures that are artifacts of the harness.

## 7. WSL

A seat inside WSL behaves like Linux, with one wrinkle worth knowing: tools you
have installed on the Windows side are visible across the mount, and the suite
looks there when the Linux side has nothing. `r4t engine cursor quota` reads the
editor's database on the Windows side for exactly this reason, so you do not
need a second editor install inside WSL.

## 8. Known limits

- **Process teardown reaches only the immediate child.** Python's
  `start_new_session` is silently ignored on Windows, so terminating a run
  terminates what it spawned and not that process's own children. A stuck grandchild
  may need Task Manager. Tracked upstream in the project's issues.
- **`cmd.exe` and newlines**, section 3. Open by design decision, not by
  oversight — the fix is a real launcher executable, which is what pip does for
  console scripts for this same reason.

## When something looks wrong

Start here, in this order:

```powershell
ar3            # suite status
ar3 doctor     # prerequisite probes, one line each
a8s ls         # nodes, and whether they are actually running
```

`ar3 doctor` names what is missing rather than what is broken, which is usually
the faster question on a fresh Windows machine.
