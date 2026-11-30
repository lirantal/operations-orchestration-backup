# Changesets

Run `npx --no-install changeset` from the repository root to record a
user-facing package change. Commit the generated Markdown file with the change.

The release workflow on `master` creates a release PR for pending changesets
and publishes versioned packages after that PR is merged. CI-only changes
do not require a package version bump.
