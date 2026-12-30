# kata

Read `CLAUDE.md` first: it covers the rule engine, the permission ceiling and what was learned on real devices.

## Code Review Rules

### Rules must not fail silently

- Treat anything that makes an existing rule in `automations/` stop loading or stop firing, or that reports an action as done when it did not happen, as P1.
- Validation returns every problem and never throws.

### Dependency updates

- For a major update, or a minor one below 1.0, read the release notes of every version in between and check each place `app/` or `cli/` uses the package.
- For an update to a GitHub Action, compare the inputs and outputs the files in `.github/` use with the new version, and check whether it needs another runner, Node version or token permission. Actions stay pinned to a full commit hash with the version in a comment.
- The Gradle lockfiles must match `gradle/libs.versions.toml`. CI refreshes them on a Dependabot branch and adds a commit.
- A major update of the Android Gradle Plugin is a planned migration, not something to merge from a Dependabot pull request.
