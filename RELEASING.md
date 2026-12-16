# Releasing LightBlue

LightBlue is built by GitHub Actions and published to nuget.org on demand.

## Builds

- **CI** (`.github/workflows/ci.yml`) builds every push to `master` as a stable version `5.0.N`.
- **PR** (`.github/workflows/pr.yml`) builds pull requests as prerelease versions `5.0.N-xxxxxxxx`, without consuming a build number.

Every successful run keeps its packages as the `packages` artifact (retained for 90 days). Versioning is configured in `.github/versioning.env`.

## Publishing a release

1. Find the CI run for the commit you want to release (Actions → CI) and copy its run ID, the number at the end of the run URL (`.../actions/runs/<run-id>`).
2. Go to Actions → **Release** → **Run workflow**, enter the run ID and start it. Tick **dry run** to validate without publishing.
3. The **Validate build** job checks that:
   - the run succeeded
   - stable releases come from a CI run on `master`
   - the version isn't already on nuget.org and is newer than the latest stable release
   - the tag doesn't exist yet

   Its summary lists the packages and version that will be published.
4. A member of the **Maintainers** team approves the deployment to the `nuget` environment. The workflow then pushes the packages to nuget.org using [trusted publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing).
5. For stable releases, the workflow tags the built commit `v<version>` and creates a GitHub Release with generated notes and the packages attached.

Only one release runs at a time: a release that's waiting for approval holds the queue. GitHub keeps at most one more release queued behind it, so if a third is started, the queued one is cancelled.

## Beta packages from a pull request

Follow the same steps with the run ID of the PR workflow run. The prerelease packages (`5.0.N-xxxxxxxx`) are published to nuget.org without a tag or GitHub Release. Review the PR before approving: the packages contain the contributor's code.

## One-time setup

- **GitHub environment `nuget`:**
  - required reviewers: the Maintainers team
  - prevent self-review enabled
  - deployment branches limited to `master`
  - environment secret `NUGET_USER` containing the nuget.org username that owns the trusted publishing policy
- **nuget.org trusted publishing policy:**
  - owner `LightBlueProject`, repository `LightBlue`
  - workflow file `release.yml`
  - environment `nuget`
