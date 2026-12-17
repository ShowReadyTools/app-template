# Contributing

Thanks for improving this tool. The rules are short, so nobody has to police them.

## The rules

1. **Source only, never binaries.** Don't commit executables, `.app` bundles, `.dll`s, installers or zips. Releases are built from source by GitHub Actions, so every download matches the code. PRs that add binaries are closed.
2. **Every change goes through a pull request.** Nobody pushes to `main` directly, maintainers included.
3. **One change per PR.** A bug fix and a new feature are two PRs. Small PRs get reviewed well; very big ones are too big for the AI reviewer and wait for a person.
4. **The build must pass.** CI builds and tests every PR. A red PR can't be merged.
5. **An AI reviewer checks every PR.** Once CI is green, Claude reads the change and posts a plain-English summary on the PR with a verdict. Nobody has to read code.
   - **You maintain the tool** (listed in `.github/CODEOWNERS`): if the review passes, your PR merges by itself.
   - **You don't maintain it**: the maintainer reads the summary and presses **Merge** if they want the change.
   - **The reviewer flags something** (hidden downloads, data sent somewhere, secrets, binaries, destructive actions, or a PR that does something other than it says): the PR waits. Push a fix and it reviews again. A maintainer who disagrees can still merge.
6. **No secrets.** No API keys, passwords or personal paths in code. Read them from the environment or a settings file that is in `.gitignore`.
7. **Describe user-visible changes** in the PR description; it becomes the release notes.

## How to send a change

1. Fork the repo (or create a branch if you're a member of the org).
2. Make your change, then run `./scripts/test.sh` and `./scripts/build.sh`.
3. Open a pull request and fill in the template.
4. Read the AI review comment. If it raises something, push more commits to the same branch and it reviews again.

PRs with no activity for 30 days are marked stale and closed a week later. Reopen any time.

## Reporting bugs

Open an issue with the **Bug report** form. Include the app version (from the release name) and, for media tools, the `ffprobe` output of the file that failed.

## Releasing (maintainers)

Bump the version, then tag it:

```sh
git tag v1.2.0 && git push origin v1.2.0
```

The release workflow builds the app, attaches the zip and checksums to a GitHub Release, and writes release notes from the merged PRs.
