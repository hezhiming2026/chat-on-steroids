# Chat On Steroids — working rules

Use [AGENT_MAP.md](AGENT_MAP.md) as the project reference. Section numbers in older
references to AGENTS.md still identify the same sections in that file. Read the sections
relevant to the task and verify the current implementation.

## Where to look

- Product intent, identity, evidence and ownership — §§1–4.
- Startup, MCP, tool delivery, permissions, projects and files — §§5–10.
- Composer, history, extensions, accounts and the browser bridge — §§11–14.
- Resume, workers, goals, Desktop and native control — §§15–18.
- Debugging and verification — §19. Build and release — §20. Known gaps — §21.
- Completion criteria and updates to the reference — §22.

## Work within the requested scope

- Follow the user's current instructions over skill defaults. Preserve authorization,
  security and privacy boundaries. A documentation task grants no permission to install,
  commit, package or publish.
- Inspect `git status --short` and the diff of files you intend to edit. Protect existing
  changes, including unrelated edits to the same files. Never reset or clean shared work.
- Fix the first incorrect decision at its owner. Prefer removing obsolete branches to
  adding fallback state. Verify identity and ownership before mutating or sending anything.
- Keep audit-only work read-only except for the named report. When delegation is authorized,
  use the limits and independent verification requirements in §19.

## Verification and delivery

- Check documentation changes for accuracy and working references. For production edits,
  follow §19, including regression and adjacent failure cases, affected protocol endpoints,
  and the required checks for the layers changed. Browser fixes need real browser evidence.
- Follow SECURITY.md. Keep personal data, credentials and session evidence private.
  Use a GitHub noreply address and run `npm run verify:privacy` before each commit, push,
  tag or release. Publish only explicitly authorized changes based on the remote tip.
- Preserve authorship as specified in §19. Update the owning section of AGENT_MAP.md
  when behavior changes and this index when routes change. Record the changes, checks
  and remaining gaps. Distinguish source, build, installation and live behavior.
