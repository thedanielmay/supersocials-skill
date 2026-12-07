# Changelog

## 1.3.3 - 2026-12-07

- The version and tag gate now travels with the repo. `scripts/hooks/pre-commit` runs the agent-tools skills checker, and `scripts/install-hooks.sh` links it into `.git/hooks`, which a clone does not carry. `SKILLS_CHECK` points the hook at a copy of the checker kept elsewhere.

## 1.3.2 - 2026-11-23

- Adds the marketplace icon approved by Daniel (thedanielmay/agent-tools#2).
- Adds a description to marketplace.json, copied from the plugin entry, so the full check passes (thedanielmay/agent-tools#10).

## 1.3.1 - 2026-11-22

- Added the marketplace files: marketplace.json, LICENSE and CHANGELOG.md.
- Added license and metadata.version to all 7 SKILL.md files.
- Set metadata.json version to match in all 7 skill folders.
- Removed the email address from plugin.json and README.md, and added the author url, homepage, repository and license.
- Replaced the plugin install line in README.md.
- Added .gitignore.
