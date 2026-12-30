# Memory and Context

The hosted runtime keeps conversation history in process memory. There is
no long-term memory, no cross-session memory, and no shared memory across
replicas.

## What exists: `ConversationMemory`

For each `session_id`, a replica holds a `ConversationMemory` buffer:

- Messages are stored in a Python list inside that replica's process.
- The default cap is 50 messages (`AGNTSPARK_MAX_HISTORY`). Older
  messages are dropped.
- Each replica keeps at most 200 sessions (`AGNTSPARK_MAX_SESSIONS`),
  least-recently-used first.
- Tool results are stored in the transcript and sent to the model as
  user turns.

Send the `session_id` from a previous `/invoke` response to continue that
conversation **on the same replica**. If the next request lands on
another replica, that replica starts with an empty history for the id.

## What does not exist

| Claim | Reality |
|---|---|
| Long-term memory | Not implemented. Nothing is written to Postgres or disk for conversations. |
| Cross-session memory | Not implemented. A new `session_id` starts empty. |
| Cross-replica memory | Not implemented. Each replica has its own process memory. |
| Redis agent memory | Not implemented. |
| Persistent memory store | Not implemented. You must integrate an external store yourself if you need one. |

History is lost when:

- the replica restarts, is redeployed, or is replaced by scaling;
- the session is evicted from the replica's LRU map;
- a follow-up request is routed to a different replica.

If your agent depends on `session_id`, run **one replica**, or store
history outside the container.

## Redis is not used for agent memory

Core configuration still contains unused fields:

```text
MemoryConfig.backend = "redis"   # default
MemoryConfig.redis_url = "redis://localhost:6379/0"
MemoryConfig.ttl_seconds = 3600
```

`Agent` constructs `ConversationMemory` from `max_history` only. It does
not read `backend`, `redis_url` or `ttl_seconds`. The core package has no
Redis client and no Redis dependency for memory.

On the hosted platform, gateway Redis is used only for login and
registration rate limiting. Production Redis persistence is disabled.
Production agent containers are not on the Redis network, so they cannot
reach that Redis instance even if you wanted them to.

To use Redis or any other store for memory, inject your own address
through `deploy.env` and implement the storage in your image. That is a
user-built integration.

## Failed turns

If `/invoke` fails after the user message was added, the runtime rebuilds
the session agent and drops that failed user message from the recovered
history. Earlier successful turns in the same session are kept, still
only in that replica's memory.

## Practical guidance

- Treat `session_id` as a hint for short, single-replica conversations.
- Do not rely on memory for billing records, tickets, or audit logs.
- For multi-replica agents, keep application state in a store you
  operate.
