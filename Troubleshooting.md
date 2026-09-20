# Troubleshooting

Organised by the symptom in front of you, rather than by the part that caused
it. If your symptom is not here, [open a
discussion](https://github.com/ArhaanDev24/Synartesis/discussions) — and add
it here once you know the answer.

---

## The agent works, but `synartesis list` shows nothing

This is the failure worth knowing about, because nothing errors. Your agent
connected to the server directly and never went through the proxy, so nothing
was recorded and there is nothing to undo.

Run `synartesis watch` in a second terminal and ask the agent to do something.
**A live run beside zero actions is the diagnostic.**

Then check the client's config: the entry has to point at the proxy, not at
the server. `synartesis status` says which clients are covered. If the client
was already running when you installed, restart it — every MCP client reads
its config at startup.

---

## "No MCP client config was found on this machine"

Either there genuinely is none, or the client keeps its config somewhere the
locator does not look — a flatpak, a portable install, a non-default profile.

If you passed `--client`, check the spelling first: an unknown name used to
produce this exact sentence, which blamed the machine for a typo. Current
versions suggest the nearest real name instead.

Where nothing is found, point your client at the proxy by hand: the user guide
has [the config for each
one](https://synartesis.online/install.html#client-config).

---

## The agent stops on a call nobody expected

Working as designed, and worth understanding rather than working around. **A
tool no policy mentions is treated as irreversible and held for a person the
first time it is called.** Silently forwarding an unknown destructive call is
the one failure this exists to prevent.

```bash
synartesis check
```

names every tool your policy does not cover, so you meet that decision before
your agent does. Then either write a rule for it, or approve it:

```bash
synartesis gates
synartesis approve <id>
```

`synartesis watch` lets you answer holds where you are standing, which is
usually what you want while working.

---

## "Synartesis is holding this call for approval"

The message the agent sees. It is not an error in your setup — it is the gate
doing its job. The text names what is held and gives the exact `synartesis
approve` command. Approve it, then have the agent make the same call again; it
goes through.

**Do not work around it by having the agent use a different tool** to achieve
the same thing. That gets you the change with no record of it.

---

## Undo halted: "drift at sequence N"

The resource is not in the state the run left it in — somebody or something
changed it after your agent did. Undo stops rather than writing over their
work, and prints the diff.

Three ways on, and the right one depends on whose version you want:

- **Leave it.** Everything already put back stays put back. The session is
  marked `partial`.
- **Restore the resource yourself, then `undo --replan`** to rebuild the plan.
- **`undo --force`** prints every line it would write over and stops;
  `--force --yes` goes ahead. Use it when you have looked at the diff and
  decided the recorded value is the one worth keeping.

To ask before you find out the hard way:

```bash
synartesis show <session> --live
```

Unlike `undo --dry-run`, it does not stop at the first conflict — five writes
get five answers.

---

## Undo says `partial` and something is still changed

Two different causes, and the report distinguishes them:

- **`permanent`** — the action cannot be undone through this server and was
  reported and stepped over. Everything else was still reverted. This is a
  fact about the run, not a failure of it.
- **`halted`** — undo stopped at that point. Drift, an unknown outcome, or a
  reversing call that itself failed. Actions below it were left alone.

`synartesis show <id> --full` shows every argument, snapshot and inverse with
nothing elided.

---

## A call is recorded as `pending`

The server never confirmed the outcome — a timeout, or a tool-level error
after the write may already have landed. **An error is not proof that nothing
happened**, so the outcome is recorded as unknown rather than as failed, and
undo will not step past it.

Where a pre-read exists, it is consulted to settle the question instead of
guessing. Where there is none, a person has to look.

---

## The server will not start

```bash
synartesis check
```

starts every server the manifest names and reports the one that failed with
its stderr.

Nearly always a path problem. Use absolute paths in the config — a client does
not start in the directory you think it does, and `~` is not expanded inside a
JSON string. If `npx` cannot be found, the client is running with a smaller
PATH than your shell: give the full path, or `npm install -g synartesis` and
call `synartesis` directly.

---

## The journal is enormous

Expected: it holds the contents of every resource before it was written,
because that is what makes undo possible. **It grows at roughly four times the
bytes your agent writes** and never shrinks on its own.

```bash
synartesis prune
```

deletes sessions older than 30 days and `VACUUM`s. It will not touch one still
active, one holding a call waiting on a person, or one whose undo halted. A
pruned session cannot be undone afterwards, which is the whole of the trade.
Nothing prunes on a timer.

---

## The proxy stops at startup naming two fingerprints

A pinned tool's shape has changed — the server was upgraded and a tool now
takes different arguments. This is the check working: the alternative is
quietly serving a policy written for the old shape, which produces a
confident, wrong undo.

Look at what changed. If the policy still holds, re-run `synartesis pin` and
paste the new block.

---

## macOS will not open the desktop app

The builds are not signed. Open System Settings → Privacy & Security and press
**Open Anyway**, or:

```bash
xattr -dr com.apple.quarantine /Applications/Synartesis.app
```

Windows shows a SmartScreen warning behind *More info*. Both are the operating
system telling you the truth: nobody has vouched for this binary. Building
from a clone avoids the question, since an application you built is one you
have already vouched for.
