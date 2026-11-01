# Overview

Every alarm publishes to the single SNS `alerts` topic. The source of truth is
`docs/runbook.md`; read it for the per-alarm steps. Design rationale is in
[wide events and EMF](decisions-0013-wide-events-and-emf-without-langsmith)
and [business failures are terminal](decisions-0004-business-failures-are-terminal-dlq-is-for-infrastructure).
