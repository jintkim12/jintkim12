# LAN Inference Fleet | Recovering the work queue

Two jobs went to a test dispatcher with one available worker. The first started and the second stayed queued. Then the dispatcher was recreated from its saved journal. It recovered one queued job and one job whose execution status was uncertain.

Retrying both would risk running the first job twice. Dropping both would lose the second. The dispatcher keeps the pending job in the queue and sets aside the in-flight job for reconciliation.

| What the dispatcher knows | Queue behavior checked |
| --- | --- |
| A launch definitively failed | Return the job to the queue. Try it once per dispatch pass even when multiple workers are eligible. |
| The registry raised an exception during launch | Treat the outcome as uncertain. Do not automatically submit the same work to another worker. |
| The dispatcher restarted with one pending and one in flight | Restore both records with their different states. |

These three checks ran against a temporary journal and test workers. They exercise one part of a personal GPU fleet that routes local inference workloads and uses PowerShell for provisioning. They test the dispatcher's recovery decisions without requiring a physical node outage.
