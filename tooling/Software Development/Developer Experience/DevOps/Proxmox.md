---
site_uuid: b99e2bb9-8c8f-491d-adc3-09768b12a73d
image: https://www.proxmox.com/images/proxmox/Proxmox-logo-stacked-1240.png
site_name: Proxmox
title: Proxmox Virtual Environment
favicon: https://www.proxmox.com/favicon.ico
jina_last_request: 2025-03-09T06:45:07.833Z
jina_error: Error occurred
og_last_fetch: 2025-03-07T05:19:02.913Z
date_modified: 2026-12-02
date_created: 2025-03-30
url: https://www.proxmox.com/en/products/proxmox-virtual-environment/overview
og_screenshot_url: https://ik.imagekit.io/xvpgfijuw/uploads/lossless/screenshots/20250605_Proxmox_og_screenshot.jpeg
tags:
  - Software-Development
  - DevOps
  - Virtual-Environments
for_clients:
  - Laerdal
cf_last_run: 2026-12-02T01:17:46.302Z
cf_last_run_model: Perplexity sonar-pro
cf_retrieved_source_count: 1
cf_last_run_retrieval: 2026-12-02T01:17:46.302Z
---


[[Virtual Environments]] part of [[concepts/Reproducible Builds|Reproducible Builds]].

Testing [[Tooling/Software Development/Lego-Kit Engineering Tools/Backend-as-a-Service/NocoDB|NocoDB]] on [[Tooling/Software Development/Developer Experience/DevOps/Proxmox|Proxmox]]


https://www.youtube.com/live/BmeOP3K_cag?si=zULox8r7NFPsbCDy


Proxmox Virtual Environment (VE) is an open-source [[concepts/Explainers for Tooling/Virtualization Platforms]] developed by Proxmox Server Solutions GmbH, combining KVM virtual machines, LXC containers, storage, networking, clustering, and web-based administration in one platform. [^12fcdh]

## Value Proposition & Features

Proxmox positions VE as an enterprise virtualization alternative without software-license costs, monetized through optional support subscriptions and related services. [^12fcdh] [^d1cd68] Its central value is consolidating virtual machines, containers, storage, networking, and high-availability administration into a single open-source stack. [^12fcdh] [^d9kqut]

- **KVM and LXC virtualization:** Runs full virtual machines with KVM and system containers with LXC on the same platform. [^12fcdh] [^d9kqut]
- **Web and API management:** Provides an integrated web interface and API for administration. [^12fcdh] [^lw2qf1]
- **Clustering and high availability:** Supports cluster management and GUI-based HA maintenance workflows. [^lzqdy1] [^ido200]
- **Enterprise storage:** Supports shared LVM, SAN environments, multipath connectivity, iSCSI, Fibre Channel, NVMe over Fabrics, ZFS, and Ceph. [^lzqdy1] [^ido200]
- **Software-defined networking:** Includes SDN capabilities such as VRF support and WireGuard visibility. [^495hrl] [^8spc64]
- **Backup and migration integration:** Uses unique guest identities to improve tracking across backups and migrations. [^495hrl] [^8spc64]
- **Open-source licensing:** The platform is released under the GNU AGPLv3; paid subscriptions provide enterprise repositories, support, and updates. [^E1]
- **Enterprise support:** Support plans are sold per CPU socket, with optional 24/7 coverage and Arm64 support. [^ido200]

## Screenshots


![Architecture diagram showing redundant application servers, database replicas, health checks, and automatic failover across availability zones](https://pve.proxmox.com/pve-docs/images/screenshot/gui-datacenter-san.png)

## Product Roadmap / Announcements

As of December 2, 2026,

- **November 25, 2026 — Proxmox VE 9.3:** Added improved SAN and multipath configuration, production support for volume-chain snapshots on thick-provisioned LVM, unique guest identities, HA maintenance mode, custom storage-plugin support, and expanded SDN features. [^ido200] [^495hrl]
- **November 5, 2026 — Everpure partnership:** Proxmox announced official support for Everpure FlashArray storage across the FlashArray family. [^d9kqut]
- **December 1, 2026 — Development activity:** Public development discussions included weighted cluster-resource scheduling, deferred asynchronous API responses, live migration improvements, storage-backend clone offloading, and a ZFS-over-NVMe/TCP plugin. [^lw2qf1] [^fs70le]

## Recent Developments

Proxmox VE 9.3 was released on November 25, 2026, with QEMU 11.1, LXC 7, OpenZFS 2.4, and Ceph technology-preview support. [^lzqdy1] [^ido200] The release also expanded enterprise-storage and SDN capabilities, while Proxmox added Everpure as an official solution-provider partner earlier that month. [^ido200] [^d9kqut]

# History and Origin Story

Martin Maurer and Dietmar Maurer founded Proxmox Server Solutions GmbH in 2005. [^12fcdh] The company released the first stable version of Proxmox VE, version 0.9, in 2008; it combined container virtualization, KVM hypervisors, and an integrated web interface. [^12fcdh]

## Notable Team Members

Martin Maurer and Dietmar Maurer are the founders of Proxmox Server Solutions GmbH. [^12fcdh] The returned sources do not provide reliable, sufficiently detailed information about additional notable executives.

# Market Sizing

## Category, Market Size, and Category Growth

Proxmox VE belongs to the **server virtualization, container management, and software-defined infrastructure** categories. No reliable analyst or financial-journalism market-size or category-growth estimate specific enough to attribute to Proxmox was found in the returned results.

## Pricing

| Tier | Pricing |
|---|---|
| Software license | No license cost; Proxmox VE is open-source under GNU AGPLv3. [^12fcdh] [^E1] |
| Enterprise subscriptions | Optional per-socket support subscriptions; exact prices were not included in the returned results. [^ido200] |
| Support options | Basic ticket-based support, with optional 24/7 and Arm64 coverage. [^ido200] |
| Training | Professional technical training is offered; pricing was not specified. [^E1] |

# Competitive Landscape

## Who it's for, who it's not for

Proxmox VE is suited to organizations that want open-source virtualization, mixed VM-and-container workloads, cluster management, enterprise storage integration, and optional vendor support without proprietary hypervisor licensing. [^12fcdh] [^ido200] [^d9kqut]

It is less suited to buyers requiring a fully proprietary, vendor-integrated virtualization stack or a commercial platform whose primary value is bundled hardware, licensing, and single-vendor lifecycle management.

## Viable Alternatives

- **VMware vSphere:** A proprietary enterprise virtualization platform and a direct alternative for organizations prioritizing a large commercial ecosystem.
- **Microsoft Hyper-V:** A Windows-centered virtualization option for environments standardized on Microsoft infrastructure.
- **Nutanix AHV:** An enterprise hypervisor integrated with Nutanix’s hyperconverged infrastructure.
- **XCP-ng:** An open-source virtualization alternative based on the Xen ecosystem.
- **OpenStack:** A broader open-source cloud-infrastructure platform for organizations needing cloud orchestration beyond cluster virtualization.

## Competitor Table

| Competitor | Description |
|---|---|
| [VMware vSphere](https://www.vmware.com/products/cloud-foundation) | Proprietary enterprise virtualization platform for large-scale data-center environments. |
| [Microsoft Hyper-V](https://www.microsoft.com/windows-server) | Hypervisor integrated with Microsoft’s Windows Server ecosystem. |
| [Nutanix AHV](https://www.nutanix.com/products/ahv) | Enterprise hypervisor delivered as part of Nutanix’s hyperconverged infrastructure. |
| [XCP-ng](https://xcp-ng.org/) | Open-source Xen-based virtualization platform and alternative to Proxmox VE. |
| [OpenStack](https://www.openstack.org/) | Open-source infrastructure cloud platform with broader orchestration capabilities than a conventional virtualization cluster. |


***

# Sources

[^12fcdh]: [proxmox.com](https://www.proxmox.com/). [About Proxmox](https://www.proxmox.com/en/about-proxmox). Updated: 2026, Nov 21. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^lzqdy1]: [proxmox.com](https://proxmox.com/). [What's new in Proxmox VE 9.3](https://proxmox.com/de/services/training-kurse/videos/proxmox-virtual-environment/whats-new-in-proxmox-ve-9-3). Updated: 2026, Nov 25. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^ido200]: 2026, Nov 25. [proxmox.com](https://www.proxmox.com/). [Proxmox Virtual Environment 9.3 with focus on improved Enterprise storage ...](https://www.proxmox.com/en/about/company-details/press-releases/proxmox-virtual-environment-9-3). Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^d1cd68]: [proxmox.com](https://www.proxmox.com/). [About Proxmox](https://www.proxmox.com/en/about/about-us/company?ref=arabroot.io). Updated: 2026, Nov 04. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^495hrl]: 2026, Nov 25. [forum.proxmox.com](https://forum.proxmox.com/). [Proxmox Virtual Environment 9.3 released! - Proxmox Support Forum](https://forum.proxmox.com/threads/proxmox-virtual-environment-9-3-released.187799/). Updated: 2026, Dec 01. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^d9kqut]: 2026, Nov 05. [proxmox.com](https://www.proxmox.com/). [Proxmox expands enterprise storage options with Everpure FlashArray](https://www.proxmox.com/en/about/company-details/press-releases/proxmox-ve-everpure-flasharray). Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^lw2qf1]: 2026, Nov 26. [lore.proxmox.com](https://lore.proxmox.com/). [public inbox for pve-devel@lists.proxmox.com](https://lore.proxmox.com/pve-devel/?t=20261126091802-). Updated: 2026, Dec 01. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^fs70le]: 2026, Nov 26. [lore.proxmox.com](https://lore.proxmox.com/). [public inbox for pve-devel@lists.proxmox.com](https://lore.proxmox.com/pve-devel/?t=20261126131659-). Updated: 2026, Nov 27. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^8spc64]: [newsletter.proxmox.com](https://newsletter.proxmox.com/). [Proxmox Virtual Environment 9.3](https://newsletter.proxmox.com/archive/b033ac13-4109-4a1f-9c80-86b9dc4dd713). Updated: 2026, Nov 26. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[10]: 2026, Nov 25. [forum.proxmox.com](https://forum.proxmox.com/). [Proxmox Virtual Environment 9.3 released!](https://forum.proxmox.com/threads/proxmox-virtual-environment-9-3-released.187800/). Updated: 2026, Dec 01. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.

## Sources (retrieved)

[^E1]: [proxmox.com](https://proxmox.com/). [Proxmox Server Solutions](https://proxmox.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
