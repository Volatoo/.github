# Contributing to Volatoo

Choose the repository that owns the change before opening an issue or pull
request. Cross-repository changes should identify the compatibility boundary
and land in dependency order.

- Use English for code, comments, commits, and repository documentation.
- Use Conventional Commit subjects in imperative mood, no longer than 72
  characters.
- Do not commit generated release images, package archives, kernels, secrets,
  signing keys, or private infrastructure state.
- Keep Gentoo compatibility explicit: ebuild changes belong in
  `volatoo-overlay`; distribution integration belongs in `Volatoo`.
- Explain the reason for a change and include proportionate test evidence.

Each repository may extend these defaults with repository-specific guidance.
