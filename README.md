# template-auto-release

A GitHub **template repository** preconfigured for automated [semantic-release] releases on
every push to `main`, plus a pull-request title check that keeps commit messages conventional
so the release is versioned correctly.

[semantic-release]: https://semantic-release.gitbook.io/

## What's inside

| Path | Purpose |
|---|---|
| `.github/workflows/release.yml` | Runs semantic-release on each push to `main`: computes the next semver version from conventional commits, pushes a `v*` tag, and publishes a GitHub release. Ships with commented-out build examples for Docker, Rust, and Flutter (Android). |
| `.github/workflows/pr-lint.yml` | Validates pull-request titles against the [Conventional Commits] spec. |
| `.releaserc.yml` | semantic-release configuration. |
| `.github/dependabot.yml` | Keeps GitHub Actions current (commented examples for other ecosystems). |

[Conventional Commits]: https://www.conventionalcommits.org/

## How a release happens

1. Open a pull request with a conventional title — `feat: …`, `fix: …`, `feat(scope)!: …`.
   The **PR Lint** check validates it.
2. Squash-merge it into `main`.
3. The **Release** workflow runs on the push. semantic-release reads the conventional commits
   since the last `v*` tag and:
   - `feat:` → **minor**
   - `fix:` / `perf:` → **patch**
   - `BREAKING CHANGE:` or a `!` after the type → **major**
4. It pushes a `v<version>` tag and publishes a GitHub release with generated notes.

> A push whose commits are only `docs:` / `chore:` / `ci:` / … produces **no** release —
> semantic-release only cuts a release when a commit maps to a version bump. That is
> intentional; add `releaseRules` to the commit-analyzer plugin in `.releaserc.yml` if you want
> different behavior.

**This template repo doesn't release itself.** The release job carries an `if` guard that skips
push events on `Tichael/template-auto-release`, so merging PRs here never cuts a release. To
validate the pipeline, trigger **Release → Run workflow** manually with `dry_run` checked — it
computes the version and notes without tagging or publishing. The guard only applies to this
repository, so repos created from this template release normally.

## Using this template

1. Click **Use this template** on GitHub, or run
   `gh repo create <name> --template Tichael/template-auto-release`.
2. Uncomment and adapt the build example in `.github/workflows/release.yml` that matches your
   project (Docker / Rust / Flutter — see below).
3. Check the [rulesets](#repository-settings-rulesets) so the automated release is not blocked.
4. Make a conventional commit and watch the first release appear.

### Adapting the build step

The release workflow ships with commented-out examples for the most common project types:

- **Docker** — builds a multi-arch image and pushes it to GitHub Container Registry.
- **Rust** — `cargo build --release` plus tests.
- **Flutter (Android)** — builds a release APK.

To attach built files to the GitHub release, list them under the `assets` option of the
`@semantic-release/github` plugin in `.releaserc.yml`, or run the build from an
`@semantic-release/exec` `prepareCmd`. Example (Flutter APK):

```yaml
plugins:
  - "@semantic-release/commit-analyzer"
  - - "@semantic-release/exec"
    - prepareCmd: flutter build apk --release --build-name=${nextRelease.version}
  - "@semantic-release/release-notes-generator"
  - - "@semantic-release/github"
    - assets:
        - path: build/app/outputs/flutter-apk/app-release.apk
          label: Android APK
```

## Repository settings (rulesets)

The workflows assume two rulesets:

- **Branch protection on `main`** — require a pull request, squash-merge only, and (optionally)
  require signed commits. A signed-commits rule on `main` does **not** interfere with releases:
  semantic-release never pushes a commit to `main`, it only pushes a tag.
- **Tag ruleset for `refs/tags/v*`** — protect against deletion and force-pushes, but do
  **not** enable "require signed commits" or "restrict creations" on tags. semantic-release
  pushes an *unsigned* tag with the default `GITHUB_TOKEN`; either rule would reject it.

## Dependabot

`.github/dependabot.yml` updates GitHub Actions monthly and groups them into a single pull
request. The `commit-message` prefix keeps Dependabot's PR titles conventional so they pass the
title check. Commented blocks show how to add Cargo, Pub, Docker, and Gradle updates for other
project types.

## Conventional commits

Pull-request titles are validated against the types in
[commitizen's conventional-commit-types](https://github.com/commitizen/conventional-commit-types)
(`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`).
Only `feat`, `fix`, `perf`, and breaking changes affect the version. Allowed types and scopes can
be tuned in `.github/workflows/pr-lint.yml`.