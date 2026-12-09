# Repository instructions

This repository is the public distribution mirror for the `swift-engineering` skill (`skills/swift-engineering/`). Skill content is authored and verified in an external upstream workspace and synced here one-way for public release.

- Keep all repository content, filenames, and commit messages in English.
- Treat `skills/swift-engineering/` as read-only sync output. Make substantive edits to `SKILL.md`, `references/`, and `scripts/` upstream, then mirror the full directory into `skills/swift-engineering/` (deleting removed files and excluding `.DS_Store`, `__pycache__`, and `*.pyc`) rather than editing skill files directly in this repository.
- Maintain public packaging files (`README.md`, root `LICENSE`, `.gitignore`, and release notes) directly in this repository, keeping installation commands, baseline versions, credits, and license notices aligned with the synced `skills/swift-engineering/` package.
- Keep the distributed skill self-contained. Never commit machine-specific paths, local sync manifests, article archives, drafts, review logs, or cache artifacts (`.DS_Store`, `__pycache__/`, `*.pyc`).
- After every sync or packaging edit, validate:
  - `skills/swift-engineering/SKILL.md` frontmatter (including valid YAML and `description` within the 1,024-character Agent Skills spec limit),
  - relative Markdown links in `README.md`, `SKILL.md`, and `references/`,
  - balanced Markdown code fences across all `.md` files,
  - absence of machine-specific paths in tracked files,
  - Python syntax of `skills/swift-engineering/scripts/` (without leaving `__pycache__` behind), and
  - the complete `git status` and `git diff`.
- Preserve unrelated work. Stage only the current change and obtain explicit authorization before pushing, tagging, or publishing.
