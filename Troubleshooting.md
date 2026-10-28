# Troubleshooting

## Jobs are sent but never processed

Check these in order:

1. Does the queue name in `send` match the name in `@Process`? A typo creates two queues. The module warns when a processor uses a queue that nothing declared.
2. Is `registerWorkers` left at `true` in the process that should run workers?
3. Is the class marked with `@Processor` and listed as a provider in an imported module?
4. Does the job have a `startAfter` in the future, or does the queue policy hold it back?
5. Is the processor request scoped? The module skips those and logs a warning.

## `send` returns `null`

pg-boss did not create a job. The queue policy forbids it (for example `exclusive` while a job is queued), or a throttled send fell in an occupied slot.

## `PgBossModule.registerQueue('x') needs PgBossModule.forRoot()`

No module imported `forRoot` or `forRootAsync`. Import it once, in the root module.

## `Queue "x" is registered twice with different options`

Two `registerQueue` calls declare the same queue with different options. Make them identical, or declare the queue in one place.

## A queue option change has no effect

`policy`, `partition`, `retryDelayMax` and `heartbeatSeconds` cannot be updated on an existing queue. Delete and recreate the queue.

## A job is retried after every deploy

The process stopped without draining. Call `app.enableShutdownHooks()`, and give the platform a grace period longer than `stop.timeout`.

## A long job runs twice

It stayed active longer than `expireInSeconds` (15 minutes by default), so pg-boss treated it as stuck and retried it. Raise `expireInSeconds` on the queue or the job.

## A schedule keeps firing after I removed `@Schedule`

Schedules are stored in Postgres. Call `queue.unschedule()` once.

## `LISTEN/NOTIFY` does not wake workers

You need `useListenNotify: true` on the module and `notify: true` on the queue. It also needs a session pinned connection, so it does not work through PgBouncer in transaction pooling mode. pg-boss logs a warning when the listener cannot be established, and workers fall back to polling.

## `db.beginTransaction is not a function`

The database adapter cannot open transactions. This happens with `fromPglite`. Transactional workers need pg-boss's own connection pool, so test them against a real Postgres.

## `SyntaxError: Unexpected token 'export'`

Jest cannot load an ESM only package. See [Testing](Testing#jest) for the mock that fixes it.

## `require() of ES Module ... not supported`, or `ERR_REQUIRE_ESM`

You are on a Node version older than 22.12. Loading ESM from `require()` needs 22.12 or newer, and pg-boss 12 needs it too.

## `npm install` fails with `ERESOLVE`

A peer dependency is outside the supported range. The package supports `@nestjs/common` and `@nestjs/core` 10, 11 and 12, and `pg-boss` 12.

## A test run dies with no error

Nest calls `process.abort()` when bootstrap fails. Pass `abortOnError: false` to `NestFactory` in tests so the failure rejects instead.

Still stuck? [Open an issue](https://github.com/4reha/nestjs-pg-boss/issues) with the error and your module setup.
