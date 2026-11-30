---
wikipedia_url: https://en.wikipedia.org/wiki/Principle_of_least_privilege
date_created: 2026-11-29
date_modified: 2026-11-30
tags:
  - Security-First
  - Web-Security
  - API-Security
aliases:
  - principle of minimal privilege
  - principle of least authority
  - PoLA
  - PoLP
  - PoMP
  - principle of least privelage
cf_last_run: 2026-11-30T01:47:36.975Z
cf_last_run_model: Perplexity sonar-pro
---

# Defining and Describing Principle of Least Privilege



_The safest identity is not the one trusted most, but the one given the least power needed to work._

The **Principle of Least Privilege (PoLP)** is a security design principle requiring each user, program, process, or service to receive only the permissions and resources necessary to perform its assigned function. [^8ux1ze] It applies to both human and automated identities, and its purpose is to limit damage caused by mistakes, compromised accounts, or malicious code. [^lqfm23] [^f33usa] In the canonical formulation, “Every program and every user of the system should operate using the least set of privileges necessary to complete the job.” [^f33usa]

```mermaid
flowchart TD
    A["Assigned task"] --> B["Identify required access"]
    B --> C["Grant minimum permissions"]
    C --> D["Perform task"]
    D --> E["Review and remove excess access"]
```

# Uses in Context

- **Identity and access management:** Organizations use the principle to limit employees, administrators, applications, and service accounts to authorized accesses needed for assigned tasks. [^lqfm23]
- **Operating-system security:** Programs run with restricted privileges so that an error or exploit does not automatically control the entire system. [^f33usa]
- **Cloud and API security:** Teams apply it to roles, workload identities, API tokens, and service-to-service permissions by granting only the resources and operations required by a workload. [^8ux1ze] [^lqfm23]
- **Secure software design:** Developers use capability restrictions, sandboxing, and privilege separation to contain faults and reduce the impact of compromised components. [^f33usa]
- **Governance and compliance:** Least privilege appears as the NIST SP 800-53 AC-6 access-control requirement. [^lqfm23]
- **User-experience design:** Interfaces can expose only the actions appropriate to a user’s task or role, reducing accidental changes and unauthorized operations. [^2wjg7n]

# History of Use

## Origins

- The principle is most strongly associated with Jerome H. Saltzer and Michael D. Schroeder’s paper **“The Protection of Information in Computer Systems,”** whose revised version was published in 1975 and drew on experience with protected time-sharing systems such as Multics. [^f33usa] [^0ex6vu]
- Saltzer and Schroeder listed least privilege as one of their basic information-protection principles, defining it as operation with “the least set of privileges necessary to complete the job.” [^f33usa]
- Their stated security rationale was damage limitation: least privilege “limits the damage that can result from an accident or error.” [^f33usa]

## Evolution

- **1970s — Operating-system design:** The principle emerged as a general protection rule for users and programs in multiuser computing systems, where separating principals and limiting access reduced the consequences of errors. [^f33usa] [^0ex6vu]
- **2010s — Formal security controls:** NIST incorporated least privilege into SP 800-53 as control AC-6, requiring only authorized access necessary for organizational tasks. [^lqfm23]
- **Cloud and service-based computing — Identity-centered enforcement:** The principle expanded from local users and processes to service accounts, workload identities, APIs, and distributed systems; NIST’s definition explicitly includes processes acting on behalf of users. [^8ux1ze] [^lqfm23]

# Best Real-World Examples

- [Multics](https://web.cse.unsw.edu.au/~cs9242/22/papers/Saltzer_Schroeder_75.pdf) — Its protected time-sharing context helped motivate Saltzer and Schroeder’s formulation of least privilege. [^f33usa]
- [NIST SP 800-53 AC-6](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-53r5.pdf) — Codifies least privilege as an organizational access-control requirement. [^lqfm23]
- [OpenBSD](https://www.openbsd.org/) — Represents the operating-system tradition of reducing the authority available to components and services; this example is an application of the principle rather than evidence that OpenBSD originated it.
- [Linux capabilities](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Splits traditionally powerful superuser authority into more granular capabilities, enabling processes to receive narrower privileges.
- [OWASP](https://owasp.org/) — Popularizes least-privilege guidance for application and API security, where excessive permissions can magnify the impact of a compromised account.
- [Kubernetes](https://kubernetes.io/) — Applies least privilege through role-based authorization, service accounts, and permissions scoped to particular resources and operations.
- [HashiCorp Vault](https://developer.hashicorp.com/vault) — Exemplifies short-lived, policy-controlled access for applications and operators rather than permanent broad credentials.

# Case Studies

Saltzer and Schroeder’s 1975 work translated a practical operating-system problem into a reusable security principle. In a multiuser system, users and programs routinely perform tasks that require access to valuable information, but granting unrestricted authority makes ordinary mistakes disproportionately dangerous. Their formulation connected privilege minimization with damage containment: if a program or user lacks unrelated authority, an error or compromise has a narrower blast radius. [^f33usa] [^0ex6vu] The case shows that least privilege began as a systems-design discipline, not as a compliance slogan.

NIST later converted the principle into an operational control for organizations. SP 800-53 control AC-6 instructs organizations to allow only authorized accesses necessary to accomplish assigned tasks, explicitly covering users and processes acting on their behalf. [^lqfm23] The shift matters because it turns a broad design maxim into something that can be implemented through role definitions, access reviews, separation of duties, privileged-account controls, and system-level restrictions. It also demonstrates how an academic and systems-oriented idea became a common governance baseline without changing its central logic. [^8ux1ze] [^lqfm23]

In contemporary distributed systems, least privilege applies to service identities and APIs as well as people. A workload that needs to read one data set should not automatically receive write access to every data set; a deployment process that updates one resource should not receive unrestricted administrative authority. NIST’s definition captures this wider scope by requiring the minimum resources and authorizations needed for each entity’s function. [^8ux1ze] The modern lesson is that privilege must be bounded by task, resource, action, and—where feasible—time, so that compromise of one identity does not become compromise of the whole environment. [^8ux1ze] [^lqfm23]


***

# Sources

[^8ux1ze]: [csrc.nist.gov](https://csrc.nist.gov/). [least privilege - Glossary | CSRC](https://csrc.nist.gov/Glossary/term/least_privilege). Updated: 2026, Nov 06. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^lqfm23]: [nvlpubs.nist.gov](https://nvlpubs.nist.gov/). [Security and Privacy Controls for Information Systems and Organizations](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-53r5.pdf). Updated: 2026, Nov 24. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^f33usa]: [web.cse.unsw.edu.au](https://web.cse.unsw.edu.au/). [Saltzer and Schroeder, The Protection of Information in Computer Systems](https://web.cse.unsw.edu.au/~cs9242/22/papers/Saltzer_Schroeder_75.pdf). Updated: 2026, Nov 29. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^0ex6vu]: 2026, Nov 05. [ppc.land](https://ppc.land/). [Least-privilege access](https://ppc.land/least-privilege-access/). Updated: 2026, Nov 29. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[5]: [nistcontrols.com](https://nistcontrols.com/). [Least Privilege](https://nistcontrols.com/controls/AC-6/). Updated: 2026, Oct 18. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[6]: 2026, Nov 03. [upguard.com](https://www.upguard.com/). [AC-6: Least Privilege | NIST 800-53](https://www.upguard.com/compliance/nist-sp-800-53/ac/ac-6). Updated: 2026, Nov 25. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[7]: 2026, Mar 23. [stigviewer.com](https://www.stigviewer.com/). [Least Privilege](https://www.stigviewer.com/controls/nist-800-53/AC-6). Updated: 2026, Nov 27. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[8]: [kieranpotts.com](https://kieranpotts.com/). [Principle of least privilege](https://kieranpotts.com/garden/principle-of-least-privilege.html). Updated: 2026, Nov 25. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[9]: [azadvertizer.net](https://www.azadvertizer.net/). [NIST_SP_800-53_R5.1.1 AC.6 · Least Privilege - AzAdvertizer](https://www.azadvertizer.net/azcompliancecontrolsadvertizer/nist_sp_800-53_r5.1.1_ac.6.html). Updated: 2026, Oct 20. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
[^2wjg7n]: [ux-guidelines.com](https://www.ux-guidelines.com/). [Principle of Least Privilege: Grant Only What the Task Needs - UX Guidelines](https://www.ux-guidelines.com/principle-of-least-privilege.html). Updated: 2026, Oct 08. Generated: 2026, Nov 29. [Perplexity](https://www.perplexity.ai/) API response.
