# Agentlink v1.0.0

Final release. Agentlink stopped development on November 21, 2026, and no further releases are planned.

v1.0.0 is the v0.7.0 code, declared stable under Semantic Versioning. Agentlink was used in production and distributed through Homebrew with checksummed binaries while it was still numbered 0.x, so its version understated what it was. This release corrects the number. It adds no features and changes no behavior: the binaries differ from v0.7.0 only in the embedded version string and the Go toolchain used to build them.

## What this means for you

- If you run v0.7.0, you have the same code. Upgrading only changes the version reported by `agentlink --version`.
- If you run v0.6.0 or earlier, upgrade or uninstall. Those releases have a high-severity vulnerability, [GHSA-jjf5-5jgx-hg9g](https://github.com/snapsynapse/agentlink/security/advisories/GHSA-jjf5-5jgx-hg9g), fixed in v0.7.0.
- Remove automatic triggers installed by earlier releases: `agentlink hooks remove --all`.

## Status

The project status is [Unsupported](https://www.repostatus.org/#unsupported) under repostatus.org: it reached a stable, usable state, and all work on it has ceased. The MIT license lets anyone carry it forward.

The Homebrew formula stays deprecated and pins this release. Assistant guide 1.2.5 is unchanged and anchored to this tag.

Binaries support macOS and Linux on ARM64 and AMD64. Native Windows is not a release target. The tool registry is unchanged from v0.6.0.
