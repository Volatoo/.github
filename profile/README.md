# Volatoo

Volatoo is a Gentoo-based distribution with immutable system generations, a
verified read-only lower stack, and a disposable tmpfs writable root.

## Repositories

| Repository | Responsibility |
|---|---|
| [Volatoo](https://github.com/Volatoo/Volatoo) | Distribution integration, initramfs, persistence, image construction, installer, update client, architecture contracts, and release orchestration |
| [volatoo-overlay](https://github.com/Volatoo/volatoo-overlay) | Official Gentoo ebuild repository and Volatoo profiles |
| [portage-engine](https://github.com/Volatoo/portage-engine) | Independent binpkg build, verification, signing, and publishing service |
| [website](https://github.com/Volatoo/website) | Public website, user handbook, and release portal |
| [artwork](https://github.com/Volatoo/artwork) | Canonical logos, brand guidelines, boot artwork, and wallpapers |
| [.github](https://github.com/Volatoo/.github) | Organization profile and shared community-health defaults |

Design documents stay with the implementation they version. Release images,
packages, checksums, SBOMs, and signatures are published as artifacts rather
than stored in Git repositories.

Start with the [main project](https://github.com/Volatoo/Volatoo) and its
[roadmap](https://github.com/Volatoo/Volatoo/blob/main/ROADMAP.md).
