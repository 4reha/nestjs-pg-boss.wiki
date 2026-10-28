# Scheduling

A schedule creates a job on a recurring basis. It is stored in Postgres, so it does not depend on which instance is running, and a fleet of instances produces one job per tick, not one per instance.

Put `@Schedule` on a method that also has `@Process`. The method is both the worker and the thing the schedule runs.

```ts
@Processor('reports')
@Injectable()
export class ReportProcessor {
  @Process()
  @Schedule('0 3 * * *', { tz: 'Europe/Paris', data: { kind: 'daily' } })
  async nightly(job: Job<{ kind: string }>) {
    await this.reports.build(job.data.kind);
  }
}
```

The first argument is a cron expression or an RFC 5545 recurrence rule, which covers patterns cron cannot express:

```ts
@Schedule('FREQ=MONTHLY;BYDAY=-1FR;BYHOUR=17', { tz: 'UTC' })   // the last Friday of each month, at 17:00
```

Set `tz` explicitly so the schedule does not depend on a default. To check an expression first, ask for its next occurrences:

```ts
const next = pgBossService.previewSchedule('0 3 * * *', { tz: 'Europe/Paris', count: 5 });
```

## Options

`@Schedule` takes every send option plus these:

| Option | Meaning |
| --- | --- |
| `data` | The payload of each job the schedule creates. |
| `tz` | The time zone the expression is evaluated in. |
| `key` | Tells several schedules on one queue apart. |
| `missed` | What to do about occurrences that came due while nothing was running. `'skip'` (the default) creates nothing. `'once'` creates one job for the most recent one. |

Every instance registers its schedules each time it starts. Registering the same schedule again updates it in place, so rolling deploys do not create duplicates.

## Schedules from code

For several schedules on one queue, such as one per tenant, create them from code. `queue.schedule(cron, data, options)` is idempotent per queue and key, so calling it on every boot is fine.

```ts
async onApplicationBootstrap() {
  for (const tenant of await this.loadTenants()) {
    await this.queue.schedule('*/15 * * * *', { tenantId: tenant.id }, { key: tenant.id, tz: 'UTC' });
  }
}
```

## Removing a schedule

Deleting `@Schedule` from the code does not delete the stored schedule. It keeps firing, and its jobs land in a queue that may no longer have a worker. Remove it explicitly, once:

```ts
await queue.unschedule();            // the schedule without a key
await queue.unschedule('nightly');   // a schedule with key 'nightly'
```

`queue.getSchedules()` lists what is stored for the queue.
