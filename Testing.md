# Testing

## Integration tests with PGlite

[PGlite](https://pglite.dev) is Postgres compiled to WebAssembly and runs in the test process, so no database is needed. Pass it to the module through the `db` option:

```ts
import { PGlite } from '@electric-sql/pglite';
import { fromPglite } from 'pg-boss';

const pglite = new PGlite();

PgBossModule.forRoot({ db: fromPglite(pglite), schema: 'test_1' });
```

A few habits keep these tests quick and independent:

- Give each test its own `schema`, so tests never see each other's jobs.
- Set `pollingIntervalSeconds: 0.5` in a worker's options. The default of 2 seconds makes every test wait.
- Pass `abortOnError: false` to `NestFactory`. By default Nest calls `process.abort()` when bootstrap fails, which kills the test runner.
- Close every app you boot, in an `afterEach`.
- Wait for the effect, not for a fixed delay.

```ts
async function waitFor<T>(read: () => T | undefined | Promise<T | undefined>, timeoutMs = 10_000): Promise<T> {
  const deadline = Date.now() + timeoutMs;
  for (;;) {
    const value = await read();
    if (value !== undefined) return value;
    if (Date.now() > deadline) throw new Error('waitFor timed out');
    await new Promise((resolve) => setTimeout(resolve, 100));
  }
}
```

The package's own [tests](https://github.com/4reha/nestjs-pg-boss/tree/main/test) follow this pattern and are a good source of examples. The PGlite adapter cannot open transactions, so transactional workers need a real Postgres.

## Real Postgres

For the parts PGlite cannot cover, such as the connection pool, `LISTEN/NOTIFY` and transactional workers, the package's tests start a throwaway Postgres 17 with `@testcontainers/postgresql`. Docker has to be running.

## Unit tests

A processor is a plain class. Call its method directly:

```ts
const processor = new EmailProcessor(fakeTransport);
await processor.send({ id: '1', name: 'email', data: { to: 'a@b.c' } } as Job<SendEmail>);
expect(fakeTransport.deliver).toHaveBeenCalledWith({ to: 'a@b.c' });
```

For a service that sends jobs, provide a fake queue under the queue's token:

```ts
const send = jest.fn().mockResolvedValue('job-1');
const moduleRef = await Test.createTestingModule({
  providers: [Mailer, { provide: getQueueToken('email'), useValue: { send } }],
}).compile();

await moduleRef.get(Mailer).welcome('a@b.c');
expect(send).toHaveBeenCalledWith({ to: 'a@b.c', subject: 'Welcome' });
```

## Jest

This package and pg-boss 12 are both ESM only, and Jest runs CommonJS by default. Importing either one then fails with `SyntaxError: Unexpected token 'export'`, even in a unit test that only needs `@InjectQueue`.

Mock the package. A file named `__mocks__/nestjs-pg-boss.ts` next to `node_modules` is used automatically:

```ts
import { Inject } from '@nestjs/common';

const noop = () => () => undefined;

export const getQueueToken = (name: string) => `PgBossQueue:${name}`;
export const InjectQueue = (name: string) => Inject(getQueueToken(name));
export const Processor = noop;
export const Process = noop;
export const ProcessBatch = noop;
export const Schedule = noop;
```

A test that boots the real module has to run in a runner that handles ESM. Vitest does without setup. Jest can too, in its experimental ESM mode: start it with `node --experimental-vm-modules`, compile with `@swc/jest`, and add a resolver for the `.js` suffixes. The repository's `jest.config.cjs` and `test/jest-resolver.cjs` are a working example.
