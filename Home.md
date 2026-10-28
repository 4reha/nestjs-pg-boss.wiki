# nestjs-pg-boss

A NestJS module for [pg-boss](https://github.com/timgit/pg-boss), a job queue that keeps its jobs in PostgreSQL. You declare queues in your modules and write workers as decorated methods on ordinary providers. The module starts and stops pg-boss together with your application.

Jobs live in the database you already run, so there is no Redis or broker to operate. A job can also be created inside the same transaction as your own data, so the job exists exactly when the data does.

```bash
npm install nestjs-pg-boss pg-boss
```

```ts
// Declare the queue
@Module({
  imports: [PgBossModule.registerQueue({ name: 'email', retryLimit: 3, retryBackoff: true })],
  providers: [Mailer, EmailProcessor],
})
export class EmailModule {}

// Send a job
await this.queue.send({ to: 'a@example.com' });

// Process it
@Processor('email')
@Injectable()
export class EmailProcessor {
  @Process()
  async send(job: Job<SendEmail>) {
    // throwing fails the job and triggers a retry
  }
}
```

## Pages

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Install, configure, send and process your first job. |
| [Queues](Queues) | Declaring queues, retry options, dead letter queues and policies. |
| [Sending Jobs](Sending-Jobs) | `send`, delays, throttling, bulk inserts and managing jobs. |
| [Processing Jobs](Processing-Jobs) | `@Process`, `@ProcessBatch`, retries and worker options. |
| [Scheduling](Scheduling) | Cron and recurrence rules with `@Schedule`. |
| [Transactions](Transactions) | Enqueueing in your transaction, and transactional workers. |
| [Flows and Pub/Sub](Flows-and-Pub-Sub) | Jobs that wait on other jobs, and events that fan out to queues. |
| [Deployment](Deployment) | Shutdown, separate API and worker processes, connection pools. |
| [Testing](Testing) | PGlite integration tests and unit tests. |
| [Troubleshooting](Troubleshooting) | Common errors and what causes them. |

## Links

- [README](https://github.com/4reha/nestjs-pg-boss#readme), the full reference.
- [Example app](https://github.com/4reha/nestjs-pg-boss/tree/main/examples/orders-api), an orders API you can run in two minutes.
- [npm package](https://www.npmjs.com/package/nestjs-pg-boss) and the [changelog](https://github.com/4reha/nestjs-pg-boss/blob/main/CHANGELOG.md).
- [pg-boss documentation](https://pgboss.io), for everything the underlying library does.

The module supports NestJS 10, 11 and 12 on Node 22.12 or newer, with pg-boss 12.
