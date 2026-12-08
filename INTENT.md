# Agentlink intent

## Status

Unsupported (repostatus.org) since 2026-11-21. v1.0.0, released 2026-12-08, is the final release: the v0.7.0 code declared stable, and no further development is planned. Changes after retirement are limited to documentation and, at the maintainer's discretion, security fixes.

## What this product is

Agentlink is a small Go CLI that keeps AI coding-tool instruction files synchronized by making one user-chosen file authoritative and linking each tool-specific alias to it with ordinary filesystem symlinks.

## Why it exists

AI coding tools read different filenames and global paths. Copying or regenerating the same instructions creates drift, hides ownership, and makes edits expensive. Agentlink keeps the mechanism inspectable: one real file, explicit configured links, no template engine, and no content transformation.

## Design invariants

1. One real source file owns instruction content.
2. Agentlink links files; it does not generate or transform their contents.
3. Dry-run must faithfully preview every filesystem mutation.
4. Regular files are replaced only through an explicit backup or force choice.
5. Directories and special files are never recursively replaced.
6. Broken or unrelated links are not removed when ownership cannot be established.
7. Errors preserve enough cause to distinguish invalid configuration, filesystem failure, unsupported layout, and external infrastructure.
8. Project and global configuration remain separate and explicit.
9. Release preparation is deterministic and mutation-free outside ignored build output; publication is a separate operation.
10. Upstream attribution remains visible in NOTICE, README, repository history, and public metadata.
11. Project configuration is untrusted: its source and links must resolve inside its repository after symlink resolution. Only the global configuration may reach other paths.

## Scope boundaries

In scope: instruction-file discovery, explicit symlink configuration, synchronization, checking, cleanup of verified managed links, tool detection, repository scanning, and removal of automatic triggers installed by earlier releases.

Out of scope: MCP configuration, prompt templating, content generation, content translation, secret management, remote execution, and ownership of the AI tools whose files Agentlink links.

Closed design input, not implemented before retirement: [instruction layering and topology diagnostics](design/instruction-layering-and-topology-2026-09.md).

## Conformance philosophy

N/A because Agentlink is a utility, not an open specification. Public claims are still treated as testable contracts and must have deterministic evidence or an explicit unautomated gap.

## Admission criteria for changes

N/A as an open-spec requirement. The product is retired; see Status. Before retirement, product changes were admitted only when they preserved the design invariants, added discriminating tests for repeatable failure modes, kept documentation and release surfaces aligned, and passed the release checklist.

## Relationships to other PAICE standards

Agentlink publishes a GuideCheck assistant guide for bounded installation and repository-verification actions. It uses the portfolio accessibility and search-contract methods for its hosted site. These integrations do not expand Agentlink's runtime scope.

The optional [repository standards declaration](repo-standards.yaml) records applicability, declared adoption, source and delivery maps, and existing verification expectations. This intent remains authoritative for purpose, boundaries, and exceptions. Declaration validation does not establish conformance or authorize command execution.

## Exceptions to Repo Standards

- `docs/llms-full.txt` is omitted because `docs/llms.txt` is a concise index of the product and its five public HTML pages. The homepage holds the generated support listing and links to three task guides and the integration reference. These linked HTML pages provide full detail; a second concatenated copy is omitted to avoid content drift. Reassess if machine consumers cannot follow these links.
- Agentlink is a standalone maintained continuation rather than a GitHub-native fork. Fork-tier lineage rules still apply through the upstream remote, NOTICE, README credit, and canonical module path.
- GitHub custom properties and repository-level action SHA-pinning enforcement are unavailable for this user-owned repository. Workflow source pins third-party actions instead.

## Changelog

- 2026-12-08: Released v1.0.0, the v0.7.0 code declared stable under Semantic Versioning. It had been used in production and distributed through Homebrew while still numbered 0.x. Status recorded as repostatus.org Unsupported.
- 2026-11-21: Retired at v0.7.0. Project configs are confined to their repository (GHSA-jjf5-5jgx-hg9g), installing automatic triggers is retired, and invariant 11 records the trust boundary.
- 2026-09-08: Added an optional standards declaration and context pointer; preserved current guide targets, native gates, exceptions, and unresolved adoption decisions.
- 2026-09-01: Added deterministic topology, dry-run, registry-invariant, explicit-config, and documentation-parity contracts; cited Limited Edition Jonathan's nested symlink workaround without expanding Agentlink into content generation.
- 2026-09-01: Clarified that Agentlink manages identical filesystem aliases while explicit real wrappers may layer tool-specific guidance; added integration metadata, config-aware scanning, and opt-in nested alias discovery without adding content generation.
- 2026-08-20: Added the first repo-scoped intent contract during the repository lifecycle pilot.
