# Working on Engawa

Read [the handoff](docs/handoff.ja.md) and [design](docs/design.ja.md) before changing behavior. The English architecture overview is a summary. The design describes proposals, not shipped capabilities.

- Keep production credentials, infrastructure identifiers, user history, private screenshots, local paths and raw logs out of this public repository. Use synthetic fixtures. Review staged files and commit identity before publishing.
- Keep clients separate from identities. An agent cannot claim owner privileges. Apply authorization to every read path, including search, attachment and event delivery.
- A successful notification is not a successful wake-up. Measure authenticated retrieval and voluntary response separately.
- Test adapters in isolation. Do not deploy, change a live bridge, or send real messages as part of automated tests.
- Preserve backwards compatibility for pending requests. Record changes to semantics in the design and include regression checks.
- No build or test harness exists at the initial handoff. Document the first reproducible commands alongside the implementation.
