# Volatoo

Volatoo is a Gentoo-based distribution with immutable system generations, a
verified read-only lower stack, and a disposable tmpfs writable root.

## Repositories

### System

| Repository | Responsibility |
|---|---|
| [Volatoo](https://github.com/Volatoo/Volatoo) | Distribution integration, initramfs, persistence, image construction, update client, and implementation-local architecture contracts |
| [volatoo-overlay](https://github.com/Volatoo/volatoo-overlay) | Official Gentoo ebuild repository and Volatoo profiles |
| [installer](https://github.com/Volatoo/installer) | Interactive and unattended installation, explicit disk plans, and installation receipts |
| [kernel](https://github.com/Volatoo/kernel) | Kernel configurations, patch series, packaging metadata, and boot compatibility |

### Release and trust

| Repository | Responsibility |
|---|---|
| [releng](https://github.com/Volatoo/releng) | Reproducible image definitions, release orchestration, promotion, and publication gates |
| [keyring](https://github.com/Volatoo/keyring) | Public verification keys, rotations, and revocations; never private keys |
| [security-advisories](https://github.com/Volatoo/security-advisories) | Volatoo-specific advisories and machine-readable vulnerability metadata |
| [qa](https://github.com/Volatoo/qa) | Complete-system QEMU, hardware, upgrade, rollback, and release qualification |

### Services and project

| Repository | Responsibility |
|---|---|
| [portage-engine](https://github.com/Volatoo/portage-engine) | Independent binpkg build, verification, signing, and publishing service |
| [website](https://github.com/Volatoo/website) | Public website, user handbook, and release portal |
| [infrastructure](https://github.com/Volatoo/infrastructure) | Shared public-service infrastructure-as-code; never secrets or state |
| [artwork](https://github.com/Volatoo/artwork) | Canonical logos, brand guidelines, boot artwork, and wallpapers |
| [rfcs](https://github.com/Volatoo/rfcs) | Cross-repository proposals, compatibility contracts, and accepted decisions |
| [.github](https://github.com/Volatoo/.github) | Organization profile and shared community-health defaults |

Design documents stay with the implementation they version. Release images,
packages, checksums, SBOMs, and signatures are published as artifacts rather
than stored in Git repositories.

Start with the [main project](https://github.com/Volatoo/Volatoo) and its
[roadmap](https://github.com/Volatoo/Volatoo/blob/main/ROADMAP.md).
