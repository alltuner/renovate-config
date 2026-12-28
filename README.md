# renovate-config

The shared [Renovate](https://docs.renovatebot.com/) preset for All Tuner's repositories.

## What it does

- Starts from `config:recommended` and runs weekly, early on Monday (`schedule:weekly`).
- Groups patch and minor library updates (Python, npm, Bun, Cargo, Go modules) into one weekly pull request, `library updates`.
- Keeps these out of that group, each in its own pull request:
  - major updates
  - minor updates from a `0.x` version, where a minor version can break
  - Docker images and digests, Compose services and every other non-library manager
  - `granian`, the application server, and the `python` and `uv` versions
- Pins GitHub Actions to full commit SHAs, with the exact version in a comment (`helpers:pinGitHubActionDigestsToSemver`). Their pins, digest updates, minor and patch updates land in one weekly pull request, `GitHub Actions`. Majors stay separate.
- Waits 7 days after a GitHub Actions release before it proposes it. Only major, minor and patch updates of version refs wait. Pins and the digest updates of a branch ref such as `dtolnay/rust-toolchain@stable` have no release timestamp, so they come without the wait. A pin runs the same code as the tag it replaces.
- Holds a digest update of an exact version tag (`# v7.0.1`) for approval on the dependency dashboard, in its own branch: it means the tag moved, which a release never should.
- Opens a weekly lock file maintenance pull request.
- Opens security fixes at once, outside the schedule and the group (`vulnerabilityAlerts`, plus OSV alerts).
- Labels every pull request `dependencies`.

## Use it

Extend a tag of this repository in the project's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>alltuner/renovate-config#v1.2.0"]
}
```

A new tag reaches a project only when its `renovate.json` moves to it, so each change to the preset lands as a reviewed pull request there.

Rules that only one project needs stay in that project's `renovate.json`. Its `packageRules` come after the preset's, so they win where both match.

## Change it

Validate before you open a pull request:

```sh
bunx --package renovate renovate-config-validator --strict --no-global default.json
```

After the merge, tag the new version (`v1.2.0`) and move each project to it.

## License

MIT
