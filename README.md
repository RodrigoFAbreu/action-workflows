# Shared GitHub Actions workflows

Common workflows reused by application repositories for tests, builds,
publication and pull-request validation.

Workflows are in `.github/workflows`. Call them from a CI job using
`RodrigoFAbreu/action-workflows/.github/workflows/<workflow>.yml@main`.
Each workflow declares its supported inputs and secrets.

Calling repositories control triggers, job dependencies and release policy.

## Standard image release pipeline

Every application image follows the same order, so a version tag always means
a fully verified release:

1. Release jobs run one at a time per repository.
2. Build the image and push it only under the commit tag (the candidate).
3. Refuse to continue if the version is already published.
4. Test the candidate (smoke test, runtime checks, app and release assets).
5. Create the GitHub release.
6. `publish-image-version.yml` gives the candidate's digest the plain `X.Y.Z`
   tag. Existing versions are immutable: the same digest is accepted, another
   one fails.
7. `promote-image.yml` points `latest` at the same digest.

Deployments follow the plain `X.Y.Z` tags (Argo CD Image Updater, semver).
`publish-image-version.yml` and `promote-image.yml` are additive; existing
callers of other workflows are unaffected.
