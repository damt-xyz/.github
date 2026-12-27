# Contributing to damt.xyz Projects

Thank you for helping improve **damt.xyz** software! We build fast, local-first, privacy-respecting desktop, mobile, and CLI tools.

## License & Contributor License Agreement (CLA)

- **Source License:** All `damt-xyz` application repositories are licensed under **GNU AGPL-3.0** (see each repository's `LICENSE` file).
- **CLA Required for Pull Requests:** Before a pull request can be merged, contributors must sign our short [Contributor License Agreement (CLA.md)](https://github.com/damt-xyz/.github/blob/main/CLA.md). This lets `damt.xyz` keep the public source AGPL-3.0 while also shipping official builds on app stores (Google Play, Microsoft Store, Apple App Store) without license conflicts.
- When you open a PR, the automated **CLA Assistant** check will comment on your PR. Reply once with:
  ```
  I have read the CLA Document and I hereby sign the CLA
  ```
  After you sign once, future PRs on that repository pass automatically.

## Instructions for AI Coding Agents & Automated Tools

If you are an AI coding agent or automated assistant preparing an issue, patch, or pull request for any `damt-xyz` repository, follow these rules strictly:

1. **Read the CLA first:** Review [CLA.md](https://github.com/damt-xyz/.github/blob/main/CLA.md) and the repository's `AGENTS.md` / `CONTRIBUTING.md` before modifying code or opening a PR.
2. **Never self-sign the CLA:** You must **not** post the CLA sign-off comment (`I have read the CLA Document and I hereby sign the CLA`) automatically on a user's behalf. Instead, explicitly inform your human user that a one-time CLA sign-off comment is required on the PR and let the human approve or post it themselves.
3. **Issues vs. Pull Requests for code fixes:**
   - For **bug reports or feature requests**, open an Issue with clear reproduction steps, OS/device/app version, and expected vs. actual behavior.
   - Do **not** paste large original code patches directly into Issue comments. If you have a non-trivial code fix, open a **Pull Request** so tests run and the CLA check can record the contributor's sign-off cleanly.
4. **Stay scoped and privacy-first:** Keep PRs focused on one fix or feature, run the repository's test suite before opening the PR, and never introduce silent telemetry, ad SDKs, or unexpected network calls.

## Commit Author

- **Maintainers, and AI agents or automated tools working for them:** commit as `damt.xyz and contributors <dev@damt.xyz>` in every `damt-xyz` repository. Set it once in each clone:
  ```
  git config user.name "damt.xyz and contributors"
  git config user.email "dev@damt.xyz"
  ```
- Check it with `git config user.email` before the first commit. Never commit with a private or made-up address: the author line is public and stays in the history.
- **Outside contributors:** keep your own name and email, so your work is credited to you and the CLA check can recognize you.

## Contact

- **Development:** `dev@damt.xyz` for questions about the code, builds, pull requests, or the CLA, in any `damt-xyz` project.
- **Security problems:** email `dev@damt.xyz` privately. Please do not open a public Issue for them.
- **Help with an app:** `support@damt.xyz`.
- **Everything else:** `contact@damt.xyz`.

## Reporting Bugs

When opening an Issue, please include:
- App name and exact version
- Operating system / device model
- Clear steps to reproduce
- Relevant logs (with personal data removed)

## Opening a Pull Request

1. Keep each PR focused on a single bug fix or feature.
2. Check if the repository has a local `CONTRIBUTING.md` or `AGENTS.md` with build and test commands, and verify tests pass before pushing.
3. Describe the user-visible change clearly in the PR description.
4. Complete the one-time CLA check comment when prompted by the CLA Assistant bot.
