# CXMind agent handoff

The public [PROMPTS.md](PROMPTS.md) is the canonical queue of scoped requests from Jon and GPT to Claude. It holds no private assets, credentials, or site source. Claude can read that file by URL without linking a GitHub account.

The current prompt, `CXM-001`, tests reading the public file and reporting back through Lovable's existing site-repo sync. It authorizes no site page or design changes. A person must ask Claude to run a prompt; a GitHub commit alone does not start an agent.
