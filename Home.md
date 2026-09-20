# Synartesis wiki

**This wiki does not repeat the documentation.** Everything about what
Synartesis is, how to install it, and what each command does lives in places
that ship with the code and are updated when the code changes:

| Looking for | It is here |
|---|---|
| What it is, and what it cannot do | [README](https://github.com/ArhaanDev24/Synartesis#readme) |
| Setting it up, step by step | [synartesis.online/install.html](https://synartesis.online/install.html) |
| The full walkthrough and manifest reference | [User guide](https://github.com/ArhaanDev24/Synartesis/blob/main/docs/synartesis-user-guide.md) |
| What changed in each release | [CHANGELOG](https://github.com/ArhaanDev24/Synartesis/blob/main/CHANGELOG.md) |

Duplicating those here would create a second copy that goes stale quietly,
which is the exact failure this project spends most of its effort avoiding.

## What is here instead

Three things that are genuinely better off editable by anybody, and that have
no natural home in the repository:

- **[Policy cookbook](Policy-cookbook)** — worked rules for servers that do
  not ship with a policy. Four servers ship with one; there are hundreds that
  do not, and the fastest way to write yours is to read one for a server
  shaped like it.
- **[Troubleshooting](Troubleshooting)** — organised by the symptom you are
  actually looking at, not by the subsystem that caused it.
- **[FAQ](FAQ)** — questions that came up more than once, usually in
  [Discussions](https://github.com/ArhaanDev24/Synartesis/discussions).

## Editing this

Anybody can. A page that is wrong is more useful than a page that is missing,
because somebody will correct it. Two requests:

1. **Say whether you ran it.** A policy you tested against the real server and
   one you wrote from its documentation are different claims, and the
   difference only matters at the moment somebody needs undo to work. This is
   the same distinction `provenance: live` and `provenance: documented` record
   in a manifest.
2. **A policy good enough to rely on belongs in the repository**, not only
   here. Open a pull request adding it under
   [`manifests/`](https://github.com/ArhaanDev24/Synartesis/tree/main/manifests)
   and it ships for everybody.
