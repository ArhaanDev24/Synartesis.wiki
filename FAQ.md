# FAQ

Questions that came up more than once. Ask a new one in
[Discussions](https://github.com/ArhaanDev24/Synartesis/discussions).

---

### Can Synartesis undo anything?

No, and the distinction is worth being exact about, because three different
limits get conflated:

1. **The world's.** An email that has been read cannot be un-read. This is the
   smallest category.
2. **The server's.** Git can undo a commit — `git reset`, the reflog, it is
   trivial. But `mcp-server-git` exposes no tool that does it, so Synartesis
   cannot, and the policy says `irreversible` and holds it. That is a limit of
   what the server put in its API, not of what is possible.
3. **The policy's.** Nobody has written the rule yet. That is every server but
   four.

Most of what cannot be undone today is (2) and (3). The honest claim is:
**Synartesis undoes what the server gives it a way to undo, and refuses to
guess about the rest.**

### Why is refusing to undo treated as a feature?

Because the dangerous failure is not "no undo" — it is an undo that reports
success and put the wrong thing back. Somebody acts on that.

This is not hypothetical. Writing the `move_file` rule the obvious way
produced exactly it: the *safe* case could not be undone, and the *dangerous*
one reported `rolled_back` over a file it had destroyed. That is why the
default for anything unclassified is irreversible-and-held.

### Does my agent need anything installed?

No. Synartesis sits between the client and the servers, and each server keeps
its own entry and its own proxy, so **no tool is renamed** — the agent sees
exactly the names it saw before.

### Does it send anything anywhere?

No. The journal is a SQLite file on your machine and the proxy talks only to
the servers your policy names. The desktop app talks to whichever model you
point it at, including ones running locally through Ollama, LM Studio or vLLM,
which send nothing anywhere either.

### Is it a sandbox?

No, and the difference matters. The container your agent runs in is
disposable; the CRM row it updated over the network is not. A sandbox protects
the machine. This protects the systems the machine reaches.

### Is it a tracing or observability tool?

No. A trace tells you `update_customer` ran forty times. It does not tell you
what the values were before, and it cannot put them back.

### What happens if the proxy crashes mid-run?

The journal runs `synchronous = NORMAL`, so a crash of the process or of the
CLI loses nothing; only the machine losing power can cost the tail of the
write-ahead log. A session a killed proxy left open is closed with `synartesis
close <id>`. `SYNARTESIS_SYNC=full` asks for an fsync per commit.

### Can I undo something a person changed by hand?

No, and this is deliberate rather than a gap. Synartesis records what an agent
does through the proxy, not what happens to a file. Nothing you do by hand
goes through it — **which is exactly what makes the drift check work**: when
undo reads a file and finds bytes it never recorded, it knows somebody else
has been there, and stops.

### My API keys are in the journal. Is that a leak?

It is the mechanism, not a bug in it. Putting a file back means having kept
what was in it, so the contents of every resource before it was written are in
there in plain text — including a key that was sitting in a file your agent
touched.

The journal is created `0600` in a `0700` directory and nothing is encrypted:
full-disk encryption answers a stolen laptop, permissions answer another
account on a machine you share. If that trade is not acceptable for a
particular directory, do not put it under guard.

### Which policies can I actually rely on?

- **filesystem** and **memory** are round-tripped against the real server in
  the test suite — the change made, undone, and the result compared.
- **git** is round-tripped for the one thing it can do. That server exposes
  nothing that restores content, so the policy holds a single compensation.
  Proven: staging comes off the index with the working tree untouched, a
  commit is held, a branch switch is reported as permanent. Note that
  undoing the agent's `git_add` unstages a person's hand-staged work too —
  which is why it is recorded as a compensation and not an undo.
- **github** has never run against a real account. It says `provenance:
  documented` so you know.

### What does `provenance: live` actually claim?

Narrower than it sounds: the policy has met its server and the tools take the
arguments it passes them. It does **not** say undo has been round-tripped.
`synartesis check` prints that caveat under the server list rather than
letting one word stand for both.

### Can the CLI and the desktop app undo each other's work?

Yes. They share one journal and one undo engine; the window is a conversation
in front of the same thing.

### Does it work on Windows?

The release attaches a Windows installer, and **no CI job compiles or
exercises it** — the matrix is Linux and macOS. It is expected to work, the
code has no platform-specific paths outside `src/locate.ts` and
`src/install/clients.ts`, and nobody has proved it. If you run Windows, a
report either way is genuinely useful.

### How do I write a policy for my own server?

Start with `synartesis init <name> -- <command>`, which drafts everything
fail-closed, then open it up one tool at a time. The [Policy
cookbook](Policy-cookbook) has worked rules for each shape.
