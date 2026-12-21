# Project notes

A short log of how this repository and its tooling were set up.

## Repository

- `cancer-trials-lit` is a literature survey of oncology clinical trials.
- The README describes the purpose, scope and intended method. No trial entries have been added yet.

## Tooling

- GitHub is connected to Claude through Zapier. This connection can read and write repository files.
- An earlier direct GitHub connection was read-only, so writes to repositories failed with a permissions error.

## Automation

A Zapier workflow adds a starter `README.md` to each newly created repository:

- Trigger: a new repository is created in this GitHub account.
- Forks are skipped.
- If a README already exists, nothing is changed.
- The starter README is built from the repository name and description.

## Not connected yet

- Gmail, Google Calendar and Slack were offered during setup but have not been connected.

## Next steps

- Define sources and inclusion criteria for trial entries.
- Choose an entry template and a folder structure.
- Add the first entries.
