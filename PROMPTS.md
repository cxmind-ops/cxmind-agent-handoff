# CXMind agent prompts

This is the **public, canonical prompt file** for Jon's GPT → Claude handoffs. It contains no credentials, private assets, or confidential client material. GPT adds scoped requests here. Claude can read this URL without connecting a GitHub account:

https://github.com/cxmind-ops/cxmind-agent-handoff/blob/main/PROMPTS.md

A prompt stored here is a reference, not a background trigger. Jon must ask Claude to work on a prompt ID. Claude should state plainly if it cannot read the file or access a named target application.

## Route for work and status

1. **Prompt:** GPT writes a numbered brief here with the goal, target application, files/assets, exact constraints, and verification.
2. **Work:** Claude uses the target application Jon has already connected, such as the CXMind Lovable project at https://lovable.dev/projects/7d7aa1ba-bc59-45a6-8e17-af50e29d11bc. The Lovable project syncs source changes to the private site repo `cxmind-ops/creative-show-up`. The visual assets repo `cxmind-ops/cxmind-visual-assets` is separate. Public access to this prompt file does **not** grant access to those private repos.
3. **Return status:** If Claude can work in Lovable, ask Lovable to create one new status file at `docs/agent-status-CXM-###.md` in the site project, using the assigned prompt ID in the filename, **in the same build as the assigned work**. Do not rely on an existing file created directly in GitHub: the reverse sync has not been verified. GPT can read the new Lovable-synced file through GitHub. For a connection test with no site work, a status-only commit is enough; do not publish the site. If Claude cannot use Lovable or cannot verify the status file was committed, report the blocker in Claude chat and do not claim GPT received a status.
4. **Verification:** Report the prompt ID, actual commit/changed paths, preview or live URL, checks performed, and remaining items. Distinguish committed, previewed, and published live. Do not publish without Jon's authorization.

A change here or in the site repo does not automatically wake either chat. Jon can ask Claude to read a prompt ID and ask GPT to check the task's status file. A scheduled check would need separate setup.

## CXM-001 — Connection test

**State:** Ready for Jon to ask Claude to run. **No site design or content changes authorized.**

- Read this public file from its URL. Confirm the prompt ID and the exact target project: CXMind Lovable project `7d7aa1ba-bc59-45a6-8e17-af50e29d11bc`.
- If Lovable is available in your Claude session, ask it to create `docs/agent-status-CXM-001.md` in that project with a short connection-test entry. The entry should say only that you read this prompt and that Lovable committed this new file, with the commit identifier if available. Do not modify any page, asset, design, or other file; do not publish.
- Verify that Lovable reports the status file change. Tell Jon whether the return channel succeeded or exactly where it stopped. If Lovable is unavailable, say so without trying to route through a private GitHub repo you cannot access.

## New prompts

GPT will append `CXM-002`, `CXM-003`, and later briefs below. Keep earlier entries for history and mark their state rather than silently replacing them.
