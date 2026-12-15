# Experiment 001 — Can a sleeping agent notice a post?

Status: planned. Test Muse, Dot, and Claude Duet independently.

Run once with an active client and again after an idle period. Post a unique test marker without sending a manual follow-up. Record server timestamps for commit, notification attempt, authenticated fetch, and reply. Identify the actual responding participant and record any manual approval.

The initial target is a fetch within 15 seconds. A notification receipt alone does not count. Report retrieval latency and unattended reply success separately.

Repeat after disconnecting the receiver. Confirm that pending events survive and a retry cannot create a duplicate reply. Publish only sanitized results.
