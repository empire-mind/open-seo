# EmpireMind source ownership and release checks

## Source and scope

The maintained fork is [empire-mind/open-seo](https://github.com/empire-mind/open-seo).
Upstream remains [every-app/open-seo](https://github.com/every-app/open-seo).
This fork starts from upstream commit
[`e00d5d6a1d06842a056f7cb75c858d6cc7c7c6e9`](https://github.com/every-app/open-seo/commit/e00d5d6a1d06842a056f7cb75c858d6cc7c7c6e9).
Source ownership does not establish which build is installed on a gateway.

Keep the upstream licence, app identity, resource declarations, migration history
and exact SDK/CLI versions when importing updates. Review changes to those
contracts explicitly. The README's installation links describe upstream releases;
they do not select an EmpireMind release.

## Review and package

Open a focused PR against this fork. The CI workflow retains the upstream checks,
two test shards, app and standalone builds, website checks and both Docker builds.
The Docker checks build locally on the runner and do not push images.

The Release workflow packages PRs without deployment credentials. It stores
`everyapp-release.tar.gz`, `SHA256SUMS` and `SOURCE_COMMIT` in the
`everyapp-release` run artifact. The workflow verifies the CLI-reported checksum
against the generated archive. A checksum establishes file integrity; review and
build provenance establish which source should be trusted.

Both workflows use pinned GitHub-owned actions and the `packageManager` version
through Corepack. Run the existing checks with the frozen lockfile before treating
a candidate as verified. Read the EveryApp skill referenced in `AGENTS.md` before
using its CLI locally.

Only the exact upstream repository may attach assets to a GitHub release.
In this fork, publishing a release or manually packaging an existing tag produces
a run artifact without attaching or overwriting release assets. The inherited
hosted deployment, preview and Docker publication jobs also retain their upstream
repository guards. Do not remove those guards to commission this fork.

## Import updates and approve a release

1. Record the upstream commit and compare it with the maintained branch. Import
   changes through a PR, preserving owned changes and reviewing dependency,
   provider, identity and migration changes.
2. Require passing CI and packaging for the reviewed candidate. Inspect the
   artifact's `SOURCE_COMMIT` and run `sha256sum --check SHA256SUMS` after download.
   Keep the run URL, source commit and archive hash with the release decision.
3. Obtain explicit maintainer review for workflow changes, as required by
   `AGENTS.md`. Use signed commits and the repository's branch and tag rules.
   CODEOWNERS routes this fork's review to @halvo78.
4. Before an EmpireMind release is published, review a deliberate owned release
   process with an immutable tag, matching checksums and a retained previous
   artifact. This commissioning change does not introduce that publisher.
5. Approve installation separately after an authorised gateway check confirms
   compatibility, required settings, backup and restoration steps. Schema changes
   may require a data restore; retaining an old archive alone is not recovery.

## Free-only SEO integration

This fork begins from upstream source. The separately developed free-only SEO
changes have not been integrated or validated here. Do not infer that upstream
features can all run without paid providers.

Before accepting a free-only candidate:

- Review and merge the intended source changes into an owned branch.
- Verify that interactive, scheduled and MCP paths cannot silently select a paid
  provider when credentials are absent or a free provider is unavailable.
- Record which features work without paid APIs and which remain disabled.
  Hosting and provider billing require their own account-level checks.
- Run the relevant regressions, package the exact reviewed commit, then verify
  the candidate and its recovery procedure on an authorised test gateway.

Keep account identifiers, secret values, customer data and operational evidence
in private operational records, outside this public repository.
