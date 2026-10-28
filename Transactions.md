# Transactions

Because jobs are rows in Postgres, they can take part in your own database transactions. There are two directions: creating a job inside a transaction, and doing database work inside a worker's transaction.

## Enqueueing inside your transaction

The common bug with a separate queue is a dual write. You save an order, then send a job, and one of the two fails. You end up with an order that never gets its confirmation, or a confirmation for an order that was rolled back. Passing your transaction to `send` removes the problem. The job commits or rolls back together with your data.

```ts
await this.knex.transaction(async (trx) => {
  const [order] = await trx('orders').insert(dto).returning('*');
  await this.queue.send({ orderId: order.id }, { db: fromKnex(trx) });
});
```

If anything in the callback throws, Knex rolls back and the job disappears with the order. A worker cannot see the job before the transaction commits. Without `{ db }`, `send` uses its own connection and commits at once.

| Your library | Adapter |
| --- | --- |
| Knex | `fromKnex(trx)` |
| Kysely | `fromKysely(trx)` |
| Drizzle | `fromDrizzle(tx)` |
| Prisma | `fromPrisma(tx)` |
| PGlite | `fromPglite(db)` |
| Bun SQL | `fromBunSql(sql)` |

The adapters are re-exported from this package. Any object with an `executeSql(text, values)` method also works as `db`, which is how the [example app](https://github.com/4reha/nestjs-pg-boss/tree/main/examples/orders-api) uses a plain `pg` client.

Every write on `JobQueue` accepts `db`: `send`, `sendAfter`, `sendThrottled`, `sendDebounced`, `insert`, `schedule`, `unschedule`, `cancel`, `retry` and `deleteJob`.

## Transactional workers

A normal worker runs your handler, and pg-boss then marks the job complete in a separate step. If the process dies between the two, the handler's effects exist but the job runs again. A transactional worker runs the handler and the completion in one transaction. Everything you write through `tx` commits together with the job's completion, or rolls back if the handler throws.

```ts
@Process('fulfil', { transactional: true })
async fulfil(job: Job<{ id: string }>, tx: Db) {
  await tx.executeSql('UPDATE orders SET status = $1 WHERE id = $2', ['fulfilled', job.data.id]);
  await this.email.send({ orderId: job.data.id }, { db: tx });   // the follow-up job commits with this one
}
```

`tx` is the second parameter and is provided only when the worker is registered with `transactional: true`.

Keep in mind:

- The database adapter must be able to open transactions. pg-boss's own connection pool can. The PGlite adapter cannot, so test these workers against a real Postgres.
- The transaction holds a connection while the handler runs. Leave room in the pool, see [Deployment](Deployment#connection-pools).
- Keep handlers short. A long transaction holds locks.
- Side effects outside the database, such as an HTTP call or an email, are not rolled back. Make them safe to repeat.
