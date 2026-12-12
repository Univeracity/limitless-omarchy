# Omarchy marketplace submission and verification

The [0.2.1 verification](https://github.com/omacom/omarchy-plugin-marketplace/issues/10975)
applies to commit `6e546900f12cef27ac4562ad37acb177464f4638`. Version 0.2.2
needs its own exact-commit review. Keep **manual setup** visible in the listing.
After enabling the plugin, the owner selects **Install local runtime**.
This guide records the review boundary and the process for qualifying a newer
commit; it does not claim a security certification.

For review of the existing adapter wheel, see the
[complete contents/source mapping](WHEEL-INVENTORY.md). It covers all 20 wheel
members, including generated metadata outside the package prefix. This evidence
is separate from an update request; it preserves the published wheel and current
review target.

Authoritative process references:

- [Marketplace submission guide](https://github.com/omacom/omarchy-plugin-marketplace/blob/main/SUBMISSION.md)
- [Marketplace verification definition](https://github.com/omacom/omarchy-plugin-marketplace/blob/main/VERIFICATION.md)
- [Marketplace security baseline](https://github.com/omacom/omarchy-plugin-marketplace/blob/main/SECURITY.md)
- [Official Omarchy shell-plugin guide](https://github.com/omacom/omarchy/blob/c352b62d67456f56ca898d0e23effc1b20c25ca6/manual/32-shell-plugins.md)

## Listing metadata

- Repository: `https://github.com/Univeracity/limitless-omarchy`
- Plugin ID: `univeracity.limitless-library`
- Category: `Productivity`
- Tags: `ai`, `quickshell`, `security`
- License: Apache-2.0

The initial listing was established through
[#2039](https://github.com/omacom/omarchy-plugin-marketplace/issues/2039).
The plugin ID is its permanent marketplace identity and should not change.

## Maintainer notes

For an update, post these notes as a separate comment on the review issue.
Preserve the verification form's exact headings; it has no **Maintainer notes**
field.

> Limitless Library is a panel plus bar widget. Omarchy's ordinary Git add,
> validation, review, and enable flow runs no plugin install hook. After the
> plugin is enabled, the user may click **Install local runtime**. That explicit
> action creates a virtual environment only under
> `XDG_DATA_HOME/limitless-omarchy/runtime`. Before changing it, a
> standard-library verifier checks the complete dependency lock and both
> shipped pure-Python wheels against SHA-256 digests in the reviewed release
> manifest. The installer accepts only hash-approved binary dependencies, then
> installs the local core and adapter wheels with no index, dependency
> resolution, Git checkout, or package build. The core wheel is tied to public
> Limitless Library commit `329f162b8c94cdc04e09d3d3b7ab9099a9aaab1e`.
> Setup requires no elevated access, does not modify the system Python, and can
> be skipped; the action is why the marketplace baseline reports the
> `package-manager` review capability. Managed service
> access, exact-component installation, and enablement are separate explicit
> user actions. Method publication is local by default. It becomes automatic
> only after the user explicitly connects the official service, verifies its
> publication policy, chooses Public + Automatic, and saves that standing
> authorization. A build with no official service locator remains local-only.
>
> After that same explicit setup action, the panel may configure one named
> local MCP entry for the agent selected under Omarchy's own Default Agent
> setting. It uses the current agent client's verified MCP surface, verifies
> the exact local command/arguments, and keeps a local ownership descriptor.
> That connection exposes general and Omarchy queries, method registration,
> objective search and private outcome recording. Public search requires a
> separate preference. Registration follows the owner's chosen destination.
> It never overwrites an existing entry of that name; unavailable or unsupported
> agents are reported locally without blocking the rest of setup.

## Exact baseline result

CI pins marketplace scanner commit
`10b230a0ca54214e79ebe12b84a14814c51509dd`. The expected preflight result is

```text
outcome: review-required
blocking findings: none
review capabilities: package-manager
```

The evidence consists of the development-only installation examples in the
root README and the two package-installer calls in
`scripts/limitless-omarchy-runtime`. Both runtime calls target the isolated
panel-owned virtual environment. Unlike the rejected 0.1.0 setup shape, this
release executes no build backend and performs no mutable dependency or Git
resolution: the full graph is exact and hash-required, source distributions
are refused, and the shipped wheels are digest-bound and verified before
installation. The preflight is enforced in CI by
`scripts/verify-marketplace-baseline.mjs` against the pinned marketplace
scanner source.

The update issue's bot reports record the current scanner policy and exact
target commit. A passing pinned CI check does not replace those fresh reports
or the required maintainer review.

This result is intentionally not rewritten into an automatic `passed` result.
Removing the UI-owned setup would make first use worse and would hide the real
capability from reviewers. The marketplace's selective policy permits an
authorized maintainer to accept this exact capability and publish the exact
commit as Verified.

## External dependencies and effects

| Dependency or effect | Boundary |
| --- | --- |
| Omarchy Quattro and its Quickshell modules | Host plugin runtime; native `omarchy plugin validate` is run in CI. |
| Python 3.11+ with virtual-environment support | Required only after the user selects **Install local runtime** or directly chooses the optional CLI. |
| Explicit paste | Uses system Python 3, `wl-paste` and GNU `timeout` only after a paste gesture, with fixed arguments, a 2 KiB cap and a two-second total deadline. Missing dependencies leave typing available; no dependency is installed by paste. |
| Limitless Library | Shipped pure-Python wheel tied to a full public commit and exact digest in `runtime/bundle.json`. |
| Initial network use | Omarchy clones this repository; explicit runtime setup may fetch only exact hash-approved binary dependencies. Core and adapter wheels are local and install with no index. |
| Optional managed network use | Begins only after the explicit **Connect to Limitless Library service** action verifies release-pinned trust and the user later chooses a service action. |
| Local data | Runtime, catalog, immutable method records, sharing projections, and owner-only state live under the configured XDG data/config roots. Local paths never enter source-free public material. |
| Optional contribution | Compact method registration is a local write. Public transfer occurs only under a saved, digest-bound Public policy; Automatic + Public is an explicit standing authorization and service failure remains retryable. |
| Agent configuration | The explicit setup or connection action may add one `limitless-omarchy` user-scoped local MCP server for the current Omarchy default and owner-selected additional agents. Only verified agent-client adapters are used; collisions and modified entries are reported and preserved. |
| Privilege | No `sudo`, `pkexec`, system-Python modification, service unit, sudoers policy, or passwordless privilege path. |
| Desktop mutation | A query never changes the desktop. Reviewed exact-component installation and enablement are separate actions and use Omarchy's native lifecycle. |

## Update review checklist

The repository is public. The initial 0.1.0 candidate in
[#2039](https://github.com/omacom/omarchy-plugin-marketplace/issues/2039) was marked
`needs-fixes` because future package-index state could execute code during the
in-panel build. Version 0.1.1 replaced that path with the verified bundle. Version 0.2.0
retains that setup boundary and bundles the current core fixes, canonical method
publication, local fallback, streamlined Library and Agents views, and in-panel
sharing controls. Version 0.2.1 replaces both plugin-owned editors with
plain TextEdit and bounded explicit paste, and renders labels as plain text.
See [clipboard implementation and checks](CLIPBOARD-INPUT.md).
Version 0.2.2 adds [local-first objective search](OBJECTIVE-SEARCH.md).
A remote fallback requires separate owner consent for the panel and connected
agents. Private outcome records confer no publication authority.

1. Freeze a clean release commit after CI, current Omarchy validation, a real
   Omarchy/Hyprland visual smoke, and a fresh current-marketplace baseline.
2. Confirm the repository root contains `manifest.json`, `README.md`,
   `LICENSE`, installation and removal directions, and the owned root preview.
3. Confirm `Univeracity/limitless-omarchy` remains public, active, and
   unarchived.
4. Record the full 40-character target `main` SHA. Do not push another commit
   while the submission is being reviewed unless the submission is deliberately
   rerun against the new SHA.
5. Set the current update issue's **Target commit** to that SHA. For a future
   update without an open review, use the marketplace's **Plugin verification**
   form and choose **Verify and publish a newer upstream commit**. Keep the six
   form headings intact and put supporting notes in a separate comment. Do not
   open a duplicate review for the same update.
6. Review the bot's compatibility and static-baseline reports. The expected
   disposition is `review-required`, with no findings and only
   `package-manager`.
7. Ask a write-authorized marketplace maintainer to review that exact evidence
   and apply `approved-and-verified`. The label event and fresh rescan must bind
   the same repository, plugin ID, commit, policy version, findings, and
   capabilities.
8. Confirm the published card says **Verified** and resolves the intended
   exact commit. A later upstream commit correctly changes the public state to
   **Update unverified** until the marketplace update workflow qualifies it.

Marketplace verification is an exact-snapshot static-baseline status. It is
not a security audit, warranty, certification, or endorsement, and Omarchy
plugins remain unsandboxed code that users should review before enabling.
