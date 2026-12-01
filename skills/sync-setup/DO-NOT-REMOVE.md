# Do not remove this directory

It is kept on purpose, even when empty.

AI agent sandboxes (Claude Code, Codex) hide credential paths listed in
`rules-of-engagement/lists/hardening.md` by mounting something empty over them.
If a listed path is missing, the sandbox (bubblewrap) creates an empty
read-only placeholder file there, sometimes on the real disk. A file where a
directory belongs breaks later sandbox runs ("Can't mkdir parents ... Not a
directory") and the tool that normally uses this directory.

- Safe: letting the tool that owns this directory add its usual files here.
- To get rid of this directory, first remove its entry from `hardening.md`
  and from each agent's config.
