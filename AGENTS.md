# Repository Guidelines for AI Agents

## Git Commit Messages (Strict Requirement)

- **English only (ASCII-only)**: All git commit messages in this repository MUST be written in English using printable ASCII characters only. Do NOT use Chinese or other non-ASCII characters in commit subjects or bodies, even if your global instructions prefer another language.
- **Conventional Commits format**: The first line must follow:
  `<type>(<optional-scope>): <english description>`
  Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Local enforcement is provided by `.githooks/commit-msg` (`git config core.hooksPath .githooks`), and CI enforces the same rule on every push and pull request.

## Release & Validation Checklist

Before committing manifest or skill changes:
1. Run `node scripts/check-versions.mjs` (all 8 manifests must match).
2. Run `node scripts/build-openai-zip.mjs --check`.
3. Run `claude plugin validate .` and `claude plugin validate modelpod`.
4. Run `mcp-publisher validate`.
