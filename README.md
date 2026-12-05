# Kyle Mason

### Infrastructure & Platform Engineer · Networking · SRE · Release Engineering

📍 Greater Cleveland, OH  ·  🎯 CCNA in progress  ·  🌐 [kylemason.org](https://kylemason.org)  ·  💼 [LinkedIn](https://www.linkedin.com/in/kyle-m-468592bb/)

---

**A system that reports "green" without evidence is more dangerous than one that reports a fault.**
That principle comes from mission-critical aviation, and it is the reason the platforms I build are
read-only by default, carry the provenance of every claim, and answer `UNKNOWN` rather than guessing.

I design, build, and operate production-style infrastructure with real users, and I build the tooling that keeps it honest.
A U.S. Marine Corps infantry veteran with two combat deployments to Iraq. Afterwards, an EMS
helicopter instructor pilot and check airman, where checklists, root-cause analysis, and
zero-defect execution were the job.

## 🔀 Open Source Contributions

### [Prometheus node_exporter](https://github.com/prometheus/node_exporter): [PR #3784](https://github.com/prometheus/node_exporter/pull/3784)

**`collector/slabinfo: index duplicate slab entries`** (open, under review).
`/proc/slabinfo` can repeat a slab name, for example one kernel cache per device
instance, which made the collector emit duplicate label sets and fail the entire
scrape. The fix adds an `index` label carrying each entry's position among
same-named entries, matching the ordinal label convention used elsewhere in the
exporter, assigned after the include/exclude filter so exclusions do not leave
gaps. Verified with four regression tests (the collector's first dedicated test
file) plus updated end-to-end fixtures, `golangci-lint`, and 386/arm64
cross-builds.

## 🔧 Featured Work

### [NETFRAME](https://github.com/machismo0311/Home-Lab) · the platform

A 7-node Proxmox cluster: production-style infrastructure supporting real users across three workloads:

- **GPU compute for DUNE neutrino-physics research**
- **A multi-tenant AI/ML teaching cluster** used by university CS students
- **A self-hosted 72B-parameter LLM inference platform**

Engineered as a platform rather than a lab: VLAN-segmented Juniper and OPNsense networking, RKE2
Kubernetes, Ansible IaC, full observability, and scheduled, freshness-verified backups (restore testing pending). A self-testing virtual network
(containerlab + FRR/OSPF) asserts real reachability in CI, and the topology diagram is generated
from a source-of-truth inventory, so the build fails when the picture drifts from reality.

**The engineering record is public:**

| | |
|---|---|
| [Architecture decision records](https://github.com/machismo0311/Home-Lab/tree/main/platform/docs/adr) | Six decisions with their rejected alternatives. [ADR-026](https://github.com/machismo0311/Home-Lab/blob/main/platform/docs/adr/ADR-026-kernel-owns-admission.md) derives a limit from measured cost against a stated budget instead of choosing a round number |
| [Engineering stories](https://github.com/machismo0311/Home-Lab/blob/main/platform/docs/engineering-stories.md) | Six things that went wrong. Four are defects I found in my own work |
| [Governance model](https://github.com/machismo0311/Home-Lab/blob/main/platform/docs/governance.md) | Rules are registered with the executable witness that enforces them. A rule with no witness fails the build |
| [Release gate](https://github.com/machismo0311/Home-Lab/tree/main/release-gate) | See below |

### [netframe-monitor](https://github.com/machismo0311/netframe-monitor) · guardrails on the AI

A read-only health monitor for the cluster. The part worth reading is the trust model: a
**deterministic policy engine** decides what is allowed, an **evidence engine** scores how
well-supported a conclusion is, and the language model is confined to choosing the wording. It is
never an evidentiary source and cannot authorize an action. Read-only by construction, so it
observes the estate without being able to change it.

### [netframe-dashboard](https://github.com/machismo0311/netframe-dashboard) · operations wall display

A dependency-free Python proxy aggregates Prometheus, cluster health, Kubernetes and network state
into one always-on view.

[![NetFRAME operations wall display](https://raw.githubusercontent.com/machismo0311/netframe-dashboard/master/docs/screenshot.png)](https://github.com/machismo0311/netframe-dashboard)

### Assessment practice

I treat my own estate as a system to be **assessed**, not just built. Redacted public editions:

- **[Reliability (SRE) assessment](https://github.com/machismo0311/netframe-reliability-assessment-public)** · availability measured from live telemetry, a 12-mode FMEA, MTTR/MTBF reasoning, 3-2-1 backup gap analysis, and an RTO/RPO recovery plan.
- **[Security assessment](https://github.com/machismo0311/netframe-security-assessment-public)** · an authorized defensive assessment: rules of engagement, findings rated by severity and carried to closure with explicit lifecycle status, attack-chain analysis, and a prioritized remediation roadmap.

## 🚦 Publishing is gated, not reviewed

Publishing from a private estate is a one-way door: an address or hostname that reaches a public
repository cannot be recalled. So the publication itself is engineered.

The [release gate](https://github.com/machismo0311/Home-Lab/tree/main/release-gate) is a fail-closed
verifier: 24 checks over the candidate tree, plus a meta-check that fails the run if any registered
check did not report. A check that cannot run **fails**; it does not skip. It is proven by a
[36-mutation campaign](https://github.com/machismo0311/Home-Lab/blob/main/release-gate/scripts/publication_mutations.py)
in which each seeded defect must be caught by its *expected* check, guarded by a control requiring
the unmutated baseline to pass. The campaign runs in CI on every change.

On its first production execution it refused my own publication, and the migration stopped before
anything was committed.

## 🧭 Selected engineering decisions

The problems worth reading about are the ones with a constraint attached.

- **Sharing one GPU between live research and a classroom.** MIG is unavailable on Turing, so per-job NVIDIA MPS enforces a hard VRAM cap instead; every job runs network-less in a container; and the research partition preempts and requeues student work so a researcher can reclaim the card on demand. Research never waits, and no student job can starve another.
- **Making documentation fail the build.** A topology diagram that drifts from reality is worse than none, because it is trusted. The diagram is generated from a source-of-truth inventory and CI fails when the two disagree, which turns documentation accuracy from a habit into a gate.
- **Proving the network instead of describing it.** A containerlab topology running FRR and OSPF boots in CI and asserts genuine end-to-end reachability on every push, so a routing claim that no longer holds breaks the build.

## ⚖️ Engineering at the appropriate level of rigor

Process is proportional to blast radius. A documentation change is a commit and a review. An
infrastructure change goes through structured change control: prerequisites, blast radius, and a
rollback prepared before the change. A production change adds evidence and verification, and is not
closed until the success criteria are met and recorded.

The gates above exist because publishing from a private estate is irreversible. I would not put that
weight on a README edit.

## 🧪 How I engineer

- **Evidence before conclusions.** Design is not proof, and a runbook is not a drill. A status string is not evidence.
- **`UNKNOWN` is a valid answer.** Tooling that fills a gap with something plausible is worse than tooling that reports the gap.
- **Read-only by default.** Production changes are gated, evidenced, and reversible, with the rollback prepared and verified before the change.
- **Incidents leave an enforced invariant.** Where nothing mechanically prevents a recurrence, the incident is not finished.

## 🛠️ Technologies

- **Platform & compute:** Proxmox VE, RKE2 Kubernetes, ZFS, SLURM, Apptainer, Proxmox Backup Server
- **Networking:** VLAN design & segmentation, L2/L3 routing & switching (Juniper EX), OPNsense, DNS/DHCP high availability, 10 GbE, containerlab, FRR/OSPF
- **Automation & IaC:** Ansible, Python, Bash, Git, GitHub Actions CI
- **Observability & security:** Prometheus, Grafana, Loki, Wazuh SIEM, alerting, VLAN and firewall hardening

## 🎓 Education & Certification

- **CCNA** in progress · pursuing an **M.S. in Information Systems**
- **Google IT Support Professional Certificate** · [verify on Credly](https://www.credly.com/badges/b702a19f-4375-4efd-9836-2fe2fa96caeb)

<a href="https://www.credly.com/badges/b702a19f-4375-4efd-9836-2fe2fa96caeb"><img src="https://images.credly.com/images/f3f0fb7b-4d69-47b0-acd6-c9264725a518/linkedin_thumb_blob" alt="Google IT Support Professional Certificate badge" width="110"></a>

## ✈️ From the flight deck to the platform

- **FOQA (Flight Operational Quality Assurance)**: fleet-scale flight-data telemetry, analyzed for
  exceedances and anomalies to drive safety changes. The same discipline as observability:
  instrument everything, detect deviations, find the root cause, fix the system rather than the person
- **Blameless safety culture**: FOQA programs are non-punitive by design, and every finding feeds a
  corrective action. That is a blameless postmortem with an enforced follow-up
- **Instructor-pilot checklist discipline**: runbooks, change control, repeatable procedures
- **Mission-critical systems thinking**: reliability, redundancy, scheduled and freshness-verified backups (restore testing pending), blast-radius analysis

## 📫 Contact

📧 [kyle@kylemason.org](mailto:kyle@kylemason.org)  ·  💼 [LinkedIn](https://www.linkedin.com/in/kyle-m-468592bb/)  ·  🌐 [kylemason.org](https://kylemason.org)
