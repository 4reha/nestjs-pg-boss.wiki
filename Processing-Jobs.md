# Processing Jobs

A worker is a method on a provider. The module finds these methods when the app boots and registers each one with pg-boss.

| Decorator | On | Purpose |
| --- | --- | --- |
| `@Processor(queue?)` | a class | Marks the provider as holding workers. `queue` is the default for its methods. |
| `@Process(queue?, options?)` | a method | Handles one job at a time. |
| `@ProcessBatch(queue?, options?)` | a method | Handles up to `batchSize` jobs per call. |

Both method decorators also accept options on their own, such as `@Process({ includeMetadata: true })`.

```ts
@Processor('email')
@Injectable()
export class EmailProcessor {
  @Process()                                    // the class's queue: 'email'
  async send(job: Job<SendEmail>) {}

  @Process('email-priority')                    // a different queue
  async sendUrgent(job: Job<SendEmail>) {}

  @ProcessBatch('email-digest', { batchSize: 50 })
  async digest(jobs: Job<DigestEntry>[]) {}
}
```

A method needs a queue from its own decorator or from `@Processor('...')` on the class. The class must be a singleton provider. A request scoped or transient class cannot back a long running worker, so the module skips it and logs a warning.

The decorators check the method signature when you compile. A method declared as `(jobs: Job[])` under `@Process` is a type error.

## Failures and retries

Throw to fail a job. If it has retries left, pg-boss schedules another attempt after the queue's `retryDelay`. If not, it marks the job failed and copies it to the dead letter queue when one is set. The module logs every failure with the queue name, the job ids and the error. For a batch handler, throwing fails the whole batch.

Make handlers safe to run twice. A job can be attempted again after a crash, a timeout or a retry. A handler that charges a card needs an idempotency key, for example.

A job that stays active longer than `expireInSeconds` (15 minutes by default) counts as stuck and is retried or failed, even if your handler is still running. For long work, raise `expireInSeconds` on the queue or the job.

## Worker options

The second argument of `@Process` and `@ProcessBatch` takes pg-boss's work options.

| Option | Meaning |
| --- | --- |
| `batchSize` | Jobs per call. Only for `@ProcessBatch`. `@Process` always uses 1. |
| `localConcurrency` | Workers started for this queue in this process. |
| `pollingIntervalSeconds` | How often an idle worker checks for jobs. Default 2, minimum 0.5. |
| `includeMetadata` | Jobs arrive with `state`, timestamps and more. |
| `minPriority`, `maxPriority` | Only take jobs in a priority range. |
| `groupConcurrency`, `localGroupConcurrency` | Limit how many jobs of one `group` run at once. |
| `transactional` | Run the handler and the completion in one transaction. See [Transactions](Transactions). |

```ts
@Process('thumbnails', { localConcurrency: 4, pollingIntervalSeconds: 1 })
async resize(job: Job<{ imageId: string }>) {}
```

Any number of app instances can run workers for the same queue, and pg-boss hands each job to one of them. To scale out, start more instances.

## Startup errors

The module fails at boot for mistakes it can detect, and each message names the class and method:

- A `@Process` method with no queue anywhere.
- A `@Schedule` on a method that has no `@Process`.
- A queue declared twice with different options.
