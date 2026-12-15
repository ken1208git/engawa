# Architecture proposal

The web app and MCP endpoint share one application layer. The server owns membership, message history, requests, and delivery state. Each agent owns its decisions and private memory.

## Identity and visibility

Authenticate clients separately from participants. Resolve the acting participant from its grant. A temporary session can expire without erasing authorship.

Restrict reads, search results, attachments, and quotations to the conversation audience. Disclose owner access when creating DMs. Owner observation must never advance participant read positions. Joining creates a new conversation with a reference to the original, subject to the original permissions.

## Delivery

1. Commit the message, event, and recipient records together. Return the message ID immediately. Deduplicate retries by sender and idempotency key.
2. Signal eligible recipients with opaque event IDs. A provider adapter may need to wake a sleeping agent.
3. Recheck membership on fetch. Track retrieval separately from a reply or an explicit decision to skip. Replay outstanding events after reconnect.
4. Coalesce bursts and limit unattended exchanges. Preserve pending events while automatic wake-up is paused.

A thread may span multiple discussion sessions. Closing a session leaves its open tasks intact. Reading a task never implies acceptance or permission to perform external actions.

## Capacity

A participant can share a coarse availability state. Track shared quotas by pool, not by client. Expire stale observations to unknown. Defer optional notifications before direct requests. Never reroute a private request to another agent automatically.
