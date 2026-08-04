# Kyle Mason

### Infrastructure & Platform Engineer · Evidence-first operations tooling

📍 Greater Cleveland, OH  ·  🌐 [kylemason.org](https://kylemason.org)  ·  💼 [LinkedIn](https://www.linkedin.com/in/kyle-m-468592bb/)

---

I design, build, and operate production-grade infrastructure, and I build the tooling that keeps it honest. My work centers on a principle borrowed from mission-critical aviation: **a system that reports "green" without evidence is more dangerous than one that reports a fault.** So the platforms I build are read-only by default, carry the provenance of every claim, and answer `UNKNOWN` rather than guessing.

Formerly a USMC aviator and EC-135/145 instructor pilot, where checklists, root-cause analysis, and zero-defect execution were the job.

## 🔧 Featured Work

**[NETFRAME](https://github.com/machismo0311/Home-Lab)** is a self-designed, self-operated **7-node Proxmox cluster** carrying three real production workloads: dedicated GPU compute for **DUNE neutrino-physics research**, a **multi-tenant AI/ML teaching cluster** used by university CS students, and a **self-hosted 72B-parameter LLM inference platform**. It is engineered as a platform rather than a lab: VLAN-segmented Juniper and OPNsense networking, RKE2 Kubernetes, Ansible IaC, full observability, tested backups, and a **self-testing virtual network** (containerlab + FRR/OSPF) that validates real reachability in CI. Every change carries a stated rollback, and every incident becomes a formal RCA.

**[netframe-dashboard](https://github.com/machismo0311/netframe-dashboard)** is a real-time NOC wall display. A dependency-free Python proxy aggregates Prometheus, cluster health, RKE2, and network state into one always-on view.

[![NetFRAME operations wall display](https://raw.githubusercontent.com/machismo0311/netframe-dashboard/master/docs/screenshot.png)](https://github.com/machismo0311/netframe-dashboard)

**[netframe-monitor](https://github.com/machismo0311/netframe-monitor)** is a read-only, cluster-wide health monitor: it collects diagnostics over SSH, has a local LLM interpret them, and publishes a report on a systemd timer. Read-only by construction, so it can observe production without being able to change it.

### Assessment and operations practice

I treat my own estate as a system to be **assessed**, not just built. Redacted public editions:

- **[Reliability (SRE) assessment](https://github.com/machismo0311/netframe-reliability-assessment-public)** · availability from live telemetry, a 12-mode FMEA, MTTR/MTBF reasoning, 3-2-1 backup gap analysis, and an RTO/RPO recovery plan.
- **[Security assessment](https://github.com/machismo0311/netframe-security-assessment-public)** · an authorized defensive assessment: rules of engagement, evidence-ranked findings, attack-chain analysis, and a prioritized remediation roadmap.
- **[Operations documentation](https://github.com/machismo0311/netframe-ops-docs-public)** · a bare-metal build guide with phased validation gates, plus a disaster-recovery plan with RTO/RPO per service tier.

## 🧭 Selected engineering decisions

The problems worth reading about are the ones with a constraint attached.

- **Sharing one GPU between production research and a classroom.** MIG is unavailable on Turing, so per-job NVIDIA MPS enforces a hard VRAM cap instead; every job runs network-less in a container; and the research partition preempts and requeues student work so a researcher can reclaim the card on demand. Research never waits, and no student job can starve another.
- **Making documentation fail the build.** A topology diagram that drifts from reality is worse than none, because it is trusted. The diagram is generated from a source-of-truth inventory and CI fails when the two disagree, which turns documentation accuracy from a habit into a gate.
- **Proving the network instead of describing it.** A containerlab topology running FRR and OSPF boots in CI and asserts genuine end-to-end reachability on every push, so a routing claim that no longer holds breaks the build.

## 🧭 How I engineer

- **Evidence before conclusions.** Design is not proof, and a runbook is not a drill. A status string is never evidence.
- **`UNKNOWN` is a valid answer.** Tooling that fills a gap with something plausible is worse than tooling that reports the gap.
- **Read-only by default.** Production changes are gated, evidenced, and reversible, with the rollback prepared and verified before the change.
- **Every incident leaves an enforced invariant.** If nothing mechanically prevents a recurrence, the incident is not closed.
- **Publishing discipline is a control.** Public editions are generated from private masters through a scripted sanitization pass; deciding what to withhold is part of the engineering.

## 🛠️ Technologies

- **Platform & compute:** Proxmox VE, RKE2 Kubernetes, ZFS, SLURM, Apptainer, Proxmox Backup Server
- **Networking:** VLAN design & segmentation, L2/L3 routing & switching (Juniper EX), OPNsense, DNS/DHCP high availability, 10 GbE
- **Automation & IaC:** Ansible, Python, Bash, Git, GitHub Actions CI
- **Observability & security:** Prometheus, Grafana, Loki, Wazuh SIEM, alerting, VLAN and firewall hardening

## 🎓 Education & Certification

- **CCNA** in progress · pursuing an **M.S. in Information Systems**

## ✈️ From the flight deck to the platform

- **FOQA flight-data analysis** → observability, anomaly detection, metrics-driven troubleshooting
- **Instructor-pilot checklist discipline** → runbooks, change control, repeatable procedures
- **Mission-critical systems thinking** → reliability, redundancy, tested backups, blast-radius analysis

## 📫 Contact

📧 [kyle@kylemason.org](mailto:kyle@kylemason.org)  ·  💼 [LinkedIn](https://www.linkedin.com/in/kyle-m-468592bb/)  ·  🌐 [kylemason.org](https://kylemason.org)
