# Deployment

## Startup and shutdown

The module starts pg-boss inside an async provider. A provider that depends on it, such as a queue, is only created after `start()` has finished, so code that sends a job from `onModuleInit` always finds a ready database. If `start()` fails, the app fails to start with pg-boss's original error. Use `start: { attempts: 5 }` to retry when the database may still be booting.

Call `app.enableShutdownHooks()` in `main.ts`. Shutdown then runs in two phases:

| Phase | Nest hook | What happens |
| --- | --- | --- |
| 1 | `beforeApplicationShutdown` | Workers stop taking new jobs. Running handlers get up to `stop.timeout` to finish, while the rest of your app is still running. |
| 2 | `onApplicationShutdown` | pg-boss closes its own connection pool. |

```ts
PgBossModule.forRoot({
  connectionString: process.env.DATABASE_URL,
  stop: { graceful: true, timeout: 60_000 },
});
```

| `stop` field | Default | Meaning |
| --- | --- | --- |
| `graceful` | `true` | Wait for running handlers. With `false`, running jobs are cut off. |
| `timeout` | `30000` | Milliseconds to wait. Unfinished jobs are retried later, once their expiry passes. |
| `close` | `true` | With `false`, the pool stays open. Use it when you share the pool and close it yourself. |

With Kubernetes, set `terminationGracePeriodSeconds` longer than `stop.timeout`, or the container is killed before the drain ends. Jobs that do not finish in time are retried, so handlers must tolerate running twice.

## One process or two

By default one process sends and processes jobs. In production many teams split them: the HTTP API only sends jobs, and a separate worker deployment processes them. Each side then scales and restarts on its own.

Set `registerWorkers` from an environment variable so one build serves both roles:

```ts
PgBossModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    connectionString: config.getOrThrow('DATABASE_URL'),
    registerWorkers: config.get('ROLE') !== 'api',
  }),
});
```

With `ROLE=api` the instance creates queues and sends jobs, and registers no workers and no schedules. The worker does not need an HTTP server:

```ts
const app = await NestFactory.createApplicationContext(AppModule);
app.enableShutdownHooks();
```

Run as many worker instances as you need. pg-boss hands each job to exactly one of them.

## Connection pools

Every instance holds its own pg-boss pool, sized by `max`. Add up `max` across all instances and compare it with your database's connection limit, including the connections your app's own client uses.

Transactional workers hold a connection while the handler runs, so a worker with `localConcurrency: 10` needs room for ten connections in that pool.

## LISTEN and NOTIFY

Workers poll, which costs up to the polling interval in latency. `useListenNotify` removes most of that delay by waking workers when a job is created:

```ts
PgBossModule.forRoot({ connectionString, useListenNotify: true });
PgBossModule.registerQueue({ name: 'email', notify: true });
```

Both settings are needed. It holds one extra connection for listening and needs a session pinned connection, so it does not work through PgBouncer in transaction pooling mode. When it cannot be established, pg-boss logs a warning and continues with polling, which always stays active as a backstop.

## Schemas and permissions

pg-boss creates and migrates its own schema when it starts, so the database role needs permission to do that, or the schema has to exist beforehand. The `createSchema` and `migrate` options control this. Use a separate `schema` per environment when several share a database.

## Health checks

`PgBossService.isHealthy()` sends `SELECT 1` and returns `true` when the database answers. It never throws.

```ts
@Get('ready')
async ready() {
  if (!(await this.pgBoss.isHealthy())) {
    throw new ServiceUnavailableException('queue database unreachable');
  }
  return { status: 'ok' };
}
```

It tells you the database is reachable, not whether workers keep up. For that, watch queue depth with `queue.getInfo()` and set `warningQueueSize` on the queue.
