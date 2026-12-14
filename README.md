# Rafi

Instructions for Rafi, the assistant that comes with Arch. Rafi only works in accounts set up by Arch.

This repo holds the playbook only. It never holds practice data, logins, keys or lead details.

- `starter-skill.md`: the short skill each practice pastes into their assistant once (it's on the Start Here screen). It reads the files below fresh at the start of every chat and every scheduled run.
- `rafi.md`: Rafi's full instructions. Keep the first line `<!-- ARCH-RAFI-CORE vX -->`, or Rafi treats the read as failed.
- `setups/`: one page per Arch setup, listing what Rafi asks each practice for.
- `version.txt`: current version.

## Updating Rafi
1. Edit `rafi.md` or a setup page. Bump the Version line, the first-line version, `version.txt`, and the "What's new" line.
2. Changes reach every practice within about 5 minutes (GitHub's cache) the next time Rafi starts a chat or a run.
3. Only change the starter skill if the link or the loading rules change. Practices would have to paste it again.

## Sync to the Gist
Clinic bots load Rafi from the secret Gist, not from this repo. The **Sync to Gist** action (`.github/workflows/sync-gist.yml`) copies `rafi.md` and `setups/*.md` to the Gist after every push to main that changes them (setup pages become `setup-<name>.md` there). It needs the repository secret `GIST_TOKEN`, a GitHub token that can edit Gists. Edit here, not in the Gist: the next sync overwrites Gist edits.
