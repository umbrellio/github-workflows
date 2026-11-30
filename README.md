# umbrellio/github-workflows

Shared GitHub Actions workflows for umbrellio repositories.

## Gem release

`.github/workflows/gem-release.yml` publishes a gem whenever its version changes on `master`. Add this file to the gem's repository as `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches:
      - master

jobs:
  release:
    permissions:
      contents: write
    uses: umbrellio/github-workflows/.github/workflows/gem-release.yml@v1
    secrets:
      GEM_HOST_API_KEY: ${{ secrets.GEM_HOST_API_KEY }}
```

The repository needs exactly one `*.gemspec` in its root; the gem name and version are read from it. `GEM_HOST_API_KEY` comes from the organization secrets and is the only secret the workflow gets. Pass `with: ruby-version: "<version>"` when the gemspec needs a Ruby other than the default.

### What a run does

- Skips everything when a published (non-draft) GitHub release `v<version>` exists.
- Otherwise: checks out the `v<version>` tag if it already exists, builds the gem, pushes a missing tag at the built commit, pushes the gem to RubyGems, and creates the GitHub release with generated notes and the gem attached.
- If the version is already on RubyGems, it skips the push and attaches the published gem instead of a fresh build.
- Runs of one repository are serialized and queued in order, and every lookup (GitHub release, RubyGems, tag) fails the run on an unexpected answer instead of guessing.

A push without a version bump publishes nothing new, but if the previous release of the current version was left unfinished after its tag was pushed, it finishes it from the tagged commit. A prerelease version (such as `2.0.0.rc1`) gets a GitHub release that is not marked as latest.

### Manual recovery

Until the tag exists, nothing ties the version to the commit that bumped it. Queued runs wait in order rather than replacing each other, but if the run for a bump fails before tagging, the next run releases its own commit under that version. Re-running the failed run helps only while no later run has started: if one is already queued, cancel it first, then re-run the failed one.

The run stops and says so in these cases:

- the version is on RubyGems but has no tag: tag the released commit by hand;
- RubyGems rejected the package after the tag was pushed: delete the tag, then retry from a fixed commit;
- an existing tag points at a commit whose gemspec has another version: move or delete the tag.

### Versioning

Callers pin the `v1` tag. Compatible changes move `v1` forward; a change that needs callers to update gets `v2`.
