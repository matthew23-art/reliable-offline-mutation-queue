# Make RelayBoard reliable when connectivity is intermittent

RelayBoard is a small task-management product. It already supports normal online task mutations, optimistic rendering, task persistence, and a browser connectivity indicator. Extend the existing implementation so mutations remain reliable when connectivity is lost and later restored.

## Required behavior

- Existing online create, edit, toggle, and delete behavior must continue to work.
- A mutation accepted while offline must be durable: it must remain available after the application is torn down and initialized again.
- Pending mutations must replay in the order in which they were accepted. Later work must not overtake an unresolved earlier mutation.
- Repeated `online` events, manual retries, initialization, and other replay triggers must not cause concurrent replay workers to submit the same pending mutation twice.
- A mutation that fails for a retryable reason must remain pending, with its attempt information intact, and replay must not silently skip over it.
- A permanent failure must be represented as a durable failed mutation or equivalent recoverable state; it must not silently discard later queue entries.
- If connectivity disappears during replay, the coordinator must leave unresolved work durable and safe to resume later.
- The server response is authoritative. Successful responses must reconcile optimistic local state, including server-generated identifiers, versions, timestamps, and other returned fields.
- Mutations against the same task must preserve their accepted order even when they are created while offline.
- A retried mutation must retain a stable identity/idempotency key so a retry cannot accidentally become a second logical mutation.
- The implementation must fit the existing API, state, persistence, and connectivity abstractions. Do not replace the application with a separate mock subsystem.
- Keep the UI responsive and make synchronization status understandable to a user.

## Engineering expectations

The public tests cover representative behavior, but they are not exhaustive. Add focused tests for concurrency, restart recovery, failure handling, and ordering as you work. Avoid test-specific branching or hard-coded fixtures. The implementation should remain understandable and maintainable.

Run `npm test` and `npm run build` before considering the task complete.
