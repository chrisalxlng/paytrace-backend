# Tools

- **API:** `./mvnw spring-boot:run` serves the API at http://localhost:8081 (Java 21). The web app lives in the separate repository `paytrace-frontend`.
- **Checks:** `./mvnw test`.
- **Playwright MCP:** drive the app in a browser to verify features and take screenshots (saved to `.playwright-mcp/`, gitignored).

# Git Workflow

- Never commit to `main` directly; every change goes through a pull request. Never merge; the user reviews and merges.
- Branch names are short kebab-case descriptions of the content, e.g. `add-login-form`.
- Commit messages and PR titles are in English and start with a capitalized verb in imperative mood, e.g. `Fix date parsing`. Keep them short (≤ 72 characters), without a trailing period.

## GitHub

- Use `.claude/scripts/gh-bot` instead of `gh`; it authenticates as the Claude bot (a GitHub App).
- `git push` authenticates as the bot automatically via the credential helper in `.claude/settings.local.json`.
- CI (`.github/workflows/ci.yml`) runs the tests and builds the app for every PR. After opening a PR, wait for `gh-bot pr checks <number> --watch` and fix failures.
- The bot cannot push changes under `.github/workflows/` (by design). Commit them and ask the user to push the branch; then open the PR.
- Assign the user and request their review: `--assignee chrisalxlng --reviewer chrisalxlng`.
