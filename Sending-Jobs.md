# Sending Jobs

Inject a `JobQueue<T>` with `@InjectQueue('name')`. It is a plain provider, so you can use it in a controller, an event handler or another processor. A processor that sends a follow-up job to another queue is a common way to build a pipeline.

Payloads are stored as JSON. Dates become strings and class instances lose their methods, so send plain objects.

## send

```ts
const id = await this.queue.send({ invoiceId: 'inv_1' }, { priority: 10, retryLimit: 5 });
```

It returns the job id, or `null` when no job was created. That happens when the queue policy forbids it, or when a throttled send falls in an occupied slot.

Useful job options:

| Option | Meaning |
| --- | --- |
| `priority` | Higher numbers are fetched first. The default is 0. |
| `startAfter` | Do not run before this time. A `Date`, an ISO string, or seconds from now. |
| `singletonKey` | A key that policies and throttling use to treat jobs as the same. |
| `singletonSeconds` | At most one job per slot of this many seconds, per `singletonKey`. |
| `deadLetter` | A dead letter queue for this job. |
| `retryLimit`, `retryDelay`, `retryBackoff` | Override the queue's retry settings. |
| `expireInSeconds`, `retentionSeconds`, `deleteAfterSeconds` | Override expiry and retention. |
| `db` | Use your own connection, see [Transactions](Transactions). |

## sendAfter

```ts
await this.queue.sendAfter({ invoiceId: 'inv_1' }, 3600);                    // in an hour
await this.queue.sendAfter({ invoiceId: 'inv_1' }, new Date('2026-12-01'));  // at a date
```

## sendThrottled and sendDebounced

Both allow at most one job per time slot of `seconds`, counted per `key`.

```ts
await this.queue.sendThrottled({ userId }, 30, userId);   // a second send in the same slot is dropped and returns null
await this.queue.sendDebounced({ userId }, 30, userId);   // a colliding send is moved to the next slot
```

Use `sendThrottled` when extra requests can be ignored. With `sendDebounced`, changes that arrive during a busy slot are still processed afterwards.

## insert

Many jobs in one statement. Much cheaper than calling `send` in a loop.

```ts
await this.queue.insert([
  { data: { invoiceId: 'inv_1' } },
  { data: { invoiceId: 'inv_2' }, priority: 5 },
]);
```

## Finding and managing jobs

```ts
const jobs = await this.queue.findJobs({ data: { invoiceId: 'inv_1' } });
```

`findJobs` returns jobs with their `state`, timestamps and retry counts. You can filter by `id`, by `key` and by a subset of the payload.

| Method | What it does |
| --- | --- |
| `cancel(id)`, `resume(id)` | Cancel jobs, or put cancelled jobs back. |
| `retry(id)` | Put failed jobs back in the queue. |
| `deleteJob(id)` | Delete jobs. |
| `update(data, options)`, `upsert(data, options)` | Edit a job in place. `upsert` inserts one when nothing matches. |
| `redrive()` | On a dead letter queue, move its jobs back. |
| `getInfo()`, `getQueueStats()` | The queue's definition and live counts. |
| `deleteQueuedJobs()`, `deleteStoredJobs()`, `deleteAllJobs()` | Delete waiting jobs, finished jobs, or all of them. |

## Taking jobs yourself

`@Process` suits most work. When a consumer has to decide for itself when to take jobs, use the pull API:

```ts
const jobs = await this.queue.fetch({ batchSize: 10 });
for (const job of jobs) {
  try {
    await handle(job.data);
    await this.queue.complete(job.id, { handled: true });
  } catch (error) {
    await this.queue.fail(job.id, { message: String(error) });
  }
}
```

`touch(id)` refreshes the heartbeat of a job you are still working on.
