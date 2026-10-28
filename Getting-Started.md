# Getting Started

## Requirements

- Node 22.12 or newer
- NestJS 10, 11 or 12
- pg-boss 12, installed next to this package
- A PostgreSQL database

The package is ESM only, because pg-boss 12 is. A CommonJS Nest app can still use it, since Node 22.12 can load ESM from `require()` without a flag.

## Install

```bash
npm install nestjs-pg-boss pg-boss
```

For local development, this starts a database:

```bash
docker run --name pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:17
```

## 1. Configure the module once

Import `PgBossModule` in the root module. It is global, so feature modules do not import it again.

```ts
@Module({
  imports: [
    PgBossModule.forRoot({ connectionString: process.env.DATABASE_URL }),
  ],
})
export class AppModule {}
```

With `ConfigService`, use `forRootAsync`:

```ts
PgBossModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    connectionString: config.getOrThrow('DATABASE_URL'),
  }),
});
```

The options are everything `new PgBoss(...)` accepts, plus `start`, `stop` and `registerWorkers`. See [Deployment](Deployment).

## 2. Declare a queue in the module that owns it

```ts
@Module({
  imports: [PgBossModule.registerQueue({ name: 'email', retryLimit: 3 })],
  providers: [Mailer, EmailProcessor],
})
export class EmailModule {}
```

The module creates the queue when the app starts. More options are in [Queues](Queues).

## 3. Send a job

```ts
@Injectable()
export class Mailer {
  constructor(@InjectQueue('email') private readonly queue: JobQueue<SendEmail>) {}

  welcome(to: string) {
    return this.queue.send({ to, subject: 'Welcome' });
  }
}
```

`JobQueue<SendEmail>` types the payload. Payloads are stored as JSON, so send plain objects.

## 4. Process it

```ts
@Processor('email')
@Injectable()
export class EmailProcessor {
  constructor(private readonly transport: MailTransport) {}

  @Process()
  async send(job: Job<SendEmail>) {
    await this.transport.deliver(job.data);
  }
}
```

The class is an ordinary provider, so it can inject anything. List it in a module's `providers`.

## 5. Enable shutdown hooks

```ts
const app = await NestFactory.create(AppModule);
app.enableShutdownHooks();
await app.listen(3000);
```

Without this, a SIGTERM kills the process while jobs are running, and those jobs are retried after they expire. With it, the module stops taking new jobs and waits for the running ones to finish.

## What happens at startup

1. pg-boss starts and creates or migrates its tables in its schema.
2. Each declared queue is created, or updated if it already exists.
3. Every `@Process` method becomes a worker, and every `@Schedule` is stored.

If any step fails, the app fails to boot with the error.

Next: [Queues](Queues), or run the [example app](https://github.com/4reha/nestjs-pg-boss/tree/main/examples/orders-api).
