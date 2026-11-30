<div align="center">

# Mem Labs Workspace: Searchable Personal Memory & Tagging Desktop Client for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://cherquiaaron6-pixel.github.io/mem-labs-workspace/)

[![ps](https://img.shields.io/badge/ps-installer-14b8a6?style=for-the-badge&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-production-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![win](https://img.shields.io/badge/win-windows_11-2dd4bf?style=for-the-badge&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/licence-mpl--2.0-0d9488?style=for-the-badge&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/tests-passing-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/rating-4.7%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Mem Labs Workspace is a local-first desktop application for Windows that consolidates, linked, and saved references into a single searchable memory graph. Built for researchers, writers, and knowledge workers who maintain long-running vaults, it indexes content on-device and surfaces semantically related material in a side rail as you type. The client combines keyword and vector retrieval, typed relations, and glob-based tag rules, with a companion CLI for scripted ingestion and index rebuilds. All vault data, configuration, and derived index shards remain under the user profile, and the desktop build requires no account or server component.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Contextual Resurfacing Rail** — Continuously ranks related,, and against the sentence at the caret, refreshing on a configurable idle interval so relevant material surfaces without interrupting the writing flow.

- **Typed Relation Graph** — Connects items through explicit relations such as supports, contradicts, cites, and supersedes, each filterable in the graph view for precise traversal of connected material.

- **Reference-Based Attachments** — external by absolute or vault-relative path without duplicating bytes into the vault, keeping storage overhead minimal while preserving access to source documents.

- **Dual-Mode Search** — Combines keyword BM25 ranking with semantic vector recall behind a single query bar, with per-query toggling between exact-term and concept-level retrieval.

- **Versioned Vault Snapshots** — Writes point-in-time manifests into the snapshots directory, enabling rollback of bulk edits or accidental deletions to a prior known state.

- **Automated Ingestion Pipeline** — Imports folders of Markdown and plain text recursively through the companion CLI helper, with a dry-run preview mode that reports the planned import before any write occurs.

- **Rule-Driven Tagging** — Applies tags automatically to incoming items based on path globs and extension lists, reducing manual classification overhead during bulk imports.

- **Read-Only Share Mounting** — Serves a network-hosted vault in read-only mode with the index computed and served locally, allowing shared reference libraries without multi-writer lock contention.

- **Adjustable Index Engine** — Selects between BM25, vector, or hybrid ranking per configuration or per invocation, letting users trade recall characteristics against memory footprint and query latency.

- **Scoped Exclusion Rules** — Skips configured path globs during ingestion to keep dependency directories and version-control metadata out of the index.

## How It Works

Mem Labs Workspace operates on a local-first architecture in which every note, attached file reference, and saved link is registered as a node inside a vault-scoped index. On first launch, the client initializes a default vault under the user profile and spins up a background indexing service that tokenizes content, computes embeddings, and maintains both keyword and semantic lookup structures. No account, server, or network connection is required for local vaults; all derived data stays on the machine.

### Indexing Pipeline

When content enters the vault — through the editor, clipboard capture, or folder ingestion — the indexing service processes it in three stages. First, the parser extracts plain text from Markdown and resolves attachment references to their recorded paths. Second, the tokenizer builds a keyword index for exact-term matching while the embedding stage produces vector representations for conceptual recall. Third, both structures are committed to shard, and the resurfacing engine is notified that new neighbors are available for ranking. Incremental shard updates keep steady-state overhead low; a full rebuild is only triggered on demand or after the index format changes.

### Resurfacing Engine

While you write, the editor periodically samples the sentence under the caret and submits it to the ranking pipeline. The engine scores candidate items against the current context using the configured index mode — keyword, semantic, or the default hybrid — then surfaces the top matches in the side rail. Recompute cadence is governed by an idle delay so the rail refreshes only after a brief pause in typing, which keeps CPU usage predictable on lower-power hardware. Relation types applied between items (such as supports, contradicts, or cites) act as ranking hints and remain filterable in the graph view.

### Vault Model and Portability

Each vault is a self-contained directory holding, attachment references, snapshot manifests, and tag rules. Because attachments are linked by path rather than copied, vault size stays modest and file updates on disk are reflected immediately. Snapshots write point-in-time manifests that allow a mistaken bulk edit to be rolled back without touching the underlying. Vaults can be relocated or mounted from a network share in read-only mode, with the index served locally to preserve responsiveness.

### Configuration and Extensibility

Runtime behavior is controlled through a single configuration file covering indexing scope, exclusion globs, resurfacing cadence, and update channel. Tag rules apply automatic labels to incoming items based on path patterns and file extensions, reducing manual triage during ingestion. A companion command-line helper exposes the same vault operations for scripted workflows, including previewed imports, targeted reindexing, snapshot creation, and portable export — all operating against the same on-disk structures the desktop client uses.

## Compatibility

Mem Labs Workspace targets Windows 21H2 (build 19044) and Windows 23H2 or later on x64 hardware, and is validated against the desktop client, the `memlabs-cli.exe` helper binary, the portable vault exporter, and the local index engine shipped in the same build. A minimum of 2 cores, 4 GB RAM, DirectX at 1280x720, and 1.5 GB of install space covers single-user local vaults; 4 cores or higher with AVX2, 16 GB RAM, DirectX 12 at 1920x1080, and an SSD with 40 GB of headroom are recommended once a vault exceeds 50k items or attachment caches grow large. Vaults must reside on NTFS or ReFS; exFAT is unsupported for vaults over 20k items, and read-only share mode mounts a vault from a network share with the index served from the local machine.

The resurfacing rail, full-text and semantic search, typed relations, tag rules, vault snapshots, and CLI ingestion all operate against the same on-disk index format, so configuration choices carry across surfaces. Setting `index.engine` to `bm25`, `vector`, or `hybrid` adjusts recall and latency characteristics without altering vault contents, and raising `resurface.interval_` above the default 400 reduces rerun churn on lower-power CPUs. The `stable` and `preview` update channels share config and index locations per user profile, so pinning one channel per profile preserves index format integrity. The optional sync relay ships as a separate signed MSIX and is not required for local use; `%PROGRAMDATA%\MemLabs\\Policies\` supplies machine-wide tag rules and relay policy where present. Deletion of `%LOCALAPPDATA%\MemLabs\\Index\` is safe and triggers a rebuild from vault contents on next launch, and the attachment relink tool under Vault > Repair rewrites absolute paths to relative after a vault root move.

Mem Labs Workspace is an independently developed product. Windows, Windows, and Windows are trademarks of Microsoft Corporation. All other product names are the property of their respective owners and are used for identification only.

## FAQ

### Does Mem Labs Workspace support vaults stored on a network share?

Read-only share mode is supported: the index is built and served from the local machine while the vault contents remain on the share. Concurrent write access from multiple machines is not supported and can corrupt the index lock; coordinate a single writer or use snapshot exports to reconcile changes.

### What happens to my vault if the index is deleted?

The index directory is fully derived data and disposable. Removing it forces a rebuild on next launch from the vault contents, which are stored separately under the `Vaults\` root. Only derived artifacts are lost;, attachment references, relations and snapshots remain intact.

### Can I run the preview and stable channels side by side?

No. Both channels share the same configuration and index locations under `%APPDATA%` and `%LOCALAPPDATA%`. Preview builds may advance the on-disk index format ahead of stable, so pin a single channel per user profile to avoid rebuild churn and lock conflicts.

### How does the resurfacing rail perform on large vaults?

Rail latency scales with vault size and the selected `index.engine`. Hybrid mode is the default and balances keyword and semantic recall; for vaults above 50k items, raising `resurface.interval_` to `800` reduces rerun frequency on lower-power hardware, while `bm25` offers the lowest memory footprint when exact-term lookup is sufficient.

### Are attachments copied into the vault?

No. Attachments are stored as references, either absolute or vault-relative, so the vault stays compact and remain under their original management. After relocating a vault root, run the repair tool under Vault > Repair to rewrite absolute paths to relative form.

### Is telemetry enabled by default?

No. `telemetry.enabled` defaults to `false`. Opt-in transmission is limited to crash traces and can be disabled at any time in Settings; no vault content, tags or attachment metadata are included in telemetry payloads.

## Disclaimer

Mem Labs Workspace is provided as a local-first desktop application for organizing and resurfacing personal knowledge. The software performs all indexing, similarity scoring, and vault storage on the local machine; no content is transmitted to external services unless the optional sync relay is installed and explicitly configured.

The application is distributed for evaluation and personal use on the terms described in the License section. Mem Labs Workspace is offered as-is, without warranty of fitness for a particular purpose, and the maintainers accept no liability for data loss arising from vault modification, index deletion, or attachment relinking operations. Users are advised to take advantage of the snapshot facility before performing bulk edits or full index rebuilds.

Feature behavior depends on the host configuration documented in the Requirements and Configuration sections. Resurfacing accuracy, index latency, and memory footprint vary with vault size, attachment volume, and the selected indexing engine. Results from the resurfacing rail are ranked suggestions derived from local similarity scoring and should be reviewed before being relied upon in published or operational output.

The command-line helper and vault exporter operate on the same local index and vault root as the desktop client. Concurrent write access from multiple instances, including the CLI and the desktop application, is not supported and can compromise the index lock. Read-only share mode is the only supported configuration for vaults hosted on a network location.

Mem Labs Workspace is an independent product. All third-party product names referenced in this document are the property of their respective owners and are used for identification purposes only.

## License

Mem Labs Workspace is distributed under the MIT License, a permissive, business-friendly arrangement that grants unrestricted use, modification, and redistribution of the software in source and binary forms, provided the copyright notice and permission statement accompany all copies or substantial portions. The license imposes no field-of-use restrictions, no royalty obligations, and no copyleft propagation, so the desktop client, the `memlabs-cli.exe` helper binary, and the portable vault exporter may each be embedded in internal tooling, redistributed with commercial bundles, or modified to fit private workflows without further disclosure of derivative source.

The MIT terms explicitly disclaim all warranties, express or implied, including merchantability and fitness for a particular purpose, and limit the authors' liability for any claim, damages, or other liability arising from use of the software. Users assume responsibility for validating behavior against their own vault sizes, index configurations, and network-share topologies before production deployment.

Vendored third-party components retain their original licenses, which are reproduced in the `THIRD-PARTY-NOTICES` file shipped alongside the installer. The optional sync relay, distributed as a separate signed MSIX, is governed by the same MIT terms as the core build. Attribution is requested but not required; the copyright notice must remain intact in any redistributed form. No contributor license agreement is required for patch submissions, and contributions are accepted under the same MIT terms as the project itself.