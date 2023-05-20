## Contents
1. <a href="#quick-start">Quick Start</a>
1. <a href="#configuration">Configuration</a>
    1. <a href="#database-connection">Database Connection Options</a>
    1. <a href="#table-listeners">Table Listener Options</a>
    1. <a href="#event-queue">Event Queue Options</a>
    1. <a href="#liveness-checker">Liveness Checker Options</a>
1. <a href="#horton-instance">The Horton Instance</a>

<a name="quick-start"></a>
## Quick Start
```typescript
import Horton from '@horton/core';

const horton = new Horton({
  connectionOptions: { // See 'Database Connection Options' for details
    connectionString: 'postgres://postgres:postgrespw@127.0.0.1:5432',
  },
  tableListeners: { // See 'Table Listener Options' for details
    test_table: [ 'INSERT', 'UPDATE', 'DELETE', ],
  },
});

horton.on('test_table:INSERT', event => {
  console.log(`Processing ${event.operation} event for ${event.current.id}`);
});

await horton.connect();
```


<a name="configuration"></a>
## Configuration

<a name="database-connection"></a>
### Database Connection Options
For a detailed list of inherited connection options, refer to the [Node-Postgres Documentation](https://node-postgres.com/apis/pool).

```typescript
{
  connectionOptions: {
    ...inheritedOptions, // Refer to node-postgres documentation
    prefix: 'horton-meta', // All table / trigger / function names are prefixed with this to avoid collisions
  }
}
```

<a name="table-listeners"></a>
### Table Listener Options
```typescript
{
  tableListeners: {
    table_name: [ 'INSERT' ], // Will listen for INSERT operations on table_name
    another_table: {
      operations: [ 'INSERT', 'UPDATE', ], // Listen for INSERT and UPDATE operations
      recordColumns: [ 'id' ], // Only include 'id' column values in event payloads (event.currentRecord[column_name] and event.previousRecord[column_name])
    }
  }
}
```

<a name="event-queue"></a>
### Event Queue Options
```typescript
{
  eventQueueOptions: {
    reconciliationFrequencyMs: 15_000, // Reconciliation interval
  }
}
```

<a name="liveness-checker"></a>
### Liveness Checker Options
```typescript
{
  livenessCheckerOptions: {
    pulseIntervalMs: 10_000, // Liveness checker execution interval
    maxMissedPulses: 3, // Max number of missed pulses before emitting 'unhealthy' event and attempting to reconnect
  }
}
```

<a name="horton-instance"></a>
## The Horton Instance

