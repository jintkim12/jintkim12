# Jin Tae Kim

I work in enterprise IT support and identity and access management. At Red River Managed Services, I progressed from Systems Support Engineer I to Service Desk Team Lead. I led 5–10 engineers in a 24×7 service operations center, managed the ServiceNow queue, and coached engineers through escalations.

Before becoming team lead, I resolved 25–40 tickets a day in an environment serving more than 9,000 users. My technical work included Active Directory, Microsoft 365, Microsoft Entra ID, Group Policy, and VPN troubleshooting. I also worked part-time as a Data Center Technician at ByteDance.

I’m based in Virginia and interested in service desk leadership, IAM, and IT operations roles. [Connect with me on LinkedIn](https://www.linkedin.com/in/jin-tae-kim-09a6a5176/).

## Infrastructure and reliability projects

- **Data Center Network Maintenance Planner.** A spine failure during a simulated maintenance window left 6 of 36 Gbps unroutable. The planner found a different order for the same six changes that passed all 246 capacity checks. Switch schedules in the demo to see the same failure play out. [Live planner](https://jintkim12.github.io/network-maintenance-planner/) · [Source and verification](https://github.com/jintkim12/network-maintenance-planner)
- **SLO Incident Replay.** Two alert rules opened the same number of incidents on a local checkout service. One caught both sustained failures. The other paged on a brief burst and missed a 42-minute degradation. Scrub through the replay to see exactly when each alert fired. [Live replay](https://jintkim12.github.io/slo-incident-replay/) · [Source and tests](https://github.com/jintkim12/slo-incident-replay)

## Pinned projects

These Python projects use synthetic data to explore decisions an IT team faces on shift. Each repository includes a one-page work sample, the source code, and tests.

[Open the Service Desk Capacity Lab](https://jintkim12.github.io/service-desk-queue-recovery-simulator/) to test 45 staffing and workload scenarios, or [open the Access Review Timeline](https://jintkim12.github.io/role-change-access-review/) to follow a permission from initial review through remediation and exception expiry.

- **[Service Desk Queue Recovery Simulator](https://github.com/jintkim12/service-desk-queue-recovery-simulator)** compares two ways to assign the next ticket. With three analysts and the same 76 tickets, serving the earliest deadline raised on-time starts from 57 to 70. With two analysts, the same rule helped urgent tickets but cut total on-time starts from 22 to 17.
- **[Role Change Access Review](https://github.com/jintkim12/role-change-access-review)** traces permissions through nested groups after a job transfer. Across four simulated transfers, it found two excess grants and one missing permission. A follow-up shows why a grant needs review again when its temporary approval expires.
- **[Backup Restore Verification Lab](https://github.com/jintkim12/backup-restore-verification-lab)** checks whether the next shift can use restored data. Three SQLite restores passed integrity checks, but only one passed the handoff checks. One snapshot was 15 minutes stale. Another assigned an urgent ticket to the wrong team.

## Certifications and education

CompTIA Security+ · AWS Certified Cloud Practitioner · Microsoft 365 Certified: Fundamentals

I earned an associate’s degree in Cybersecurity at Northern Virginia Community College and am pursuing a B.S. in Cybersecurity at George Mason University.
