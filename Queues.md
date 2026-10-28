# Queues

A queue is a named list of jobs with its own retry, expiry and retention settings. Declare queues with `PgBossModule.registerQueue` in the module that owns them, usually the one that sends to them.

```ts
PgBossModule.registerQueue(
  { name: 'email', retryLimit: 3, retryDelay: 10, retryBackoff: true, deadLetter: 'email-dead' },
  'email-dead',
);
```

Each argument is a queue name or an object with a `name` and options.

## Options

A job can override the retry, expiry and retention options when it is sent.

| Option | Default | Meaning |
| --- | --- | --- |
| `retryLimit` | `2` | Retries after a failure. A job is attempted `retryLimit + 1` times. |
| `retryDelay` | `0` | Seconds before a retry. |
| `retryBackoff` | `false` | Grow the delay with each retry. |
| `retryDelayMax` | none | Upper bound for the backoff delay, in seconds. |
| `expireInSeconds` | `900` | How long a job may stay active before it counts as stuck. Raise it for long jobs. |
| `retentionSeconds` | 14 days | How long a job may wait before it is deleted. |
| `deleteAfterSeconds` | 7 days | How long a completed job is kept. `0` keeps them forever. |
| `heartbeatSeconds` | off | Workers send heartbeats, and a job without one for this long is retried. |
| `deadLetter` | none | The queue that receives jobs that ran out of retries. |
| `policy` | `standard` | How many jobs may be queued or active. Fixed at creation. |
| `partition` | `false` | Give the queue its own table. Fixed at creation. |
| `warningQueueSize` | none | Warn when more jobs than this are waiting. |
| `notify` | `false` | Send a `NOTIFY` when a job is created. See [Deployment](Deployment#listen-and-notify). |

## Dead letter queues

When a job fails and has no retries left, pg-boss copies it into the dead letter queue. That queue is an ordinary queue. You can process it, list its jobs, or move them back:

```ts
constructor(@InjectQueue('email-dead') private readonly dead: JobQueue<SendEmail>) {}

await this.dead.redrive();   // moves the jobs back to the queues they failed in
```

The module creates the dead letter queue first, whatever order you declare them in.

## Policies

| Policy | Behaviour |
| --- | --- |
| `standard` | No restriction. |
| `short` | One queued job at a time. Any number may be active. |
| `singleton` | One active job at a time. Any number may be queued. |
| `stately` | One queued and one active job at a time. |
| `exclusive` | One job, queued or active. |
| `key_strict_fifo` | Jobs with the same `singletonKey` run in order, one at a time. Every job needs a `singletonKey`. |

When a policy forbids a job, `send` creates nothing and returns `null`.

## Changing a queue later

On every start the module updates the options pg-boss allows changing, so your code stays the source of truth. `policy`, `partition`, `retryDelayMax` and `heartbeatSeconds` cannot be changed on an existing queue. Delete and recreate the queue if you need a different value.

Declaring the same queue in two modules is fine when the options are identical. Different options throw at startup and name the queue.

A `@Process` method on a queue nobody declared still works. The queue is created with defaults and the module logs one warning, because the usual cause is a typo.
