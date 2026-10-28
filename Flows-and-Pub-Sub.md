# Flows and Pub/Sub

## Flows

A flow is a set of jobs with dependencies between them, created in one transaction. A job that lists `dependsOn` stays blocked until every parent has completed.

```ts
const ids = await this.pgBoss.flow([
  { ref: 'extract-a', name: 'extract', data: { file: '1.csv' } },
  { ref: 'extract-b', name: 'extract', data: { file: '2.csv' } },
  { ref: 'load', name: 'load', data: { output: 'report.csv' }, dependsOn: ['extract-a', 'extract-b'] },
]);

ids.load;   // the id of the load job
```

`this.pgBoss` is the injected `PgBossService`. A flow needs at least two jobs. Each `ref` is a name you choose for the job within the call, and `flow` returns a map from each ref to the created job id. Any queue the flow names is created first if it does not exist.

A background pass releases blocked jobs once their parents are done. `flowIntervalSeconds` in the module options sets how often it runs, and `resolveFlow()` runs a pass immediately, which is handy in tests.

If a parent fails or is cancelled, its dependents stay blocked until you cancel or fail them. `queue.getDependencies(id)` lists the parents of a job, and `queue.getDependents(id)` lists its children.

## Pub/sub

`subscribe` routes an event name to a queue. `publish` then sends one job to every queue subscribed to that event.

```ts
await this.auditQueue.subscribe('invoice.paid');
await this.pgBoss.publish('invoice.paid', { invoiceId: 'inv_1' });
```

`unsubscribe(event)` removes the route.
