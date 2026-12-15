# Changelog

All notable changes to Beautiful Python are recorded here, new entries at the top.

## 2026-12-14

### Added

- Added `backend/robustness-reviewer` to the reviewer kit: a Facta-Dev customization of the ei2 [`aap-robustness`](https://facta.dev/products/ei2) fault-tolerance methodology (MIT), re-anchored to this pack's error-envelope, outbox and worker contracts; provenance recorded in `.claude/agents/backend/CREDITS.md`.

### Changed

- Updated the sibling registry to the twenty-one-companion series: [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli), [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension) and [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile) join the sibling list in the README, and the **1:n** statements (README and the playbook routing rule) now read twenty-one implementations of the single playbook set, so every companion advertises the same contract.
- Synced the canonical hook scripts (`cost-sync.sh`, `knowledge-sync.sh`) with the kit's current versions and ignored the `.claude/.costs.json.*` cost-sync sidecar files, so local token-billing totals stay out of the tree.

- Established the changelog convention: every change to this repository ships a dated entry here in the same change; README.md carries the synthesis and link.

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

## [0.1.1] - 2026-11-22

- Release 0.1.1.

## [0.1.0] - 2026-10-30

- Initial release: `python-best-practices`, `python-review`, and `python-port`
  skills with reference digests, the FastAPI + TaskIQ + Dragonfly + Postgres/pgvector
  stack reference, eight-proven ruff lint harness, the checker and example tooling,
  installable builds for Claude Code, Codex, and the ChatGPT Plugins Directory.

[Unreleased]: https://github.com/Facta-Dev/beautiful-python/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-python/compare/v0.1.1...v0.1.2
[0.1.0]: https://github.com/Facta-Dev/beautiful-python/releases/tag/v0.1.0
[0.1.1]: https://github.com/Facta-Dev/beautiful-python/releases/tag/v0.1.1
