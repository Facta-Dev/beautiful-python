# Credits

Provenance for agents in this directory that are adapted from external
methodologies, in the same convention as the adapted skills' `CREDITS.md` files
(see `.claude/skills/*/CREDITS.md`). One row per adapted agent.

| Artifact | Source | License | Customization |
|---|---|---|---|
| `robustness-reviewer.md` | ei2 package [`aap-robustness`](https://facta.dev/products/ei2) — Robustness and Fault Tolerance Patterns (Ch. 7), with the component-boundary discipline of ei2 `gar-component-spine` | MIT (Facta Knowledge Database) | Facta-Dev kept the source methodology — containment and recovery across execution, orchestration, governance and security tiers, the timeout/retry/checkpoint/rate-limit pattern set, the maturity-ladder triage, and the no-fabricated-numbers guardrail — and re-anchored every example to this pack's contracts (error envelope §5, persistence pagination §6, outbox lease/backoff/dead-letter §7, bounded realtime queues §8, worker loops §9, fail-closed configuration §10, observability §11), dropped the ei2 plumbing (skills, slash commands, MCP connectors), and set the file:line + smallest-fix output contract. |

Upstream license (MIT):

> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the "Software"),
> to deal in the Software without restriction, including without limitation
> the rights to use, copy, modify, merge, publish, distribute, sublicense,
> and/or sell copies of the Software, and to permit persons to whom the
> Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in
> all copies or substantial portions of the Software.
