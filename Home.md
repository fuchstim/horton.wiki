
![](https://github.com/fuchstim/horton/raw/master/images/logo.png)

<p align="center">
  <a href="https://github.com/fuchstim/horton/wiki/Usage#quick-start"><strong>Quick Start »</strong></a>
</p>

1. <a href="#what">What Is Horton?</a>
1. <a href="#problem">What Problem Does Horton Solve?</a>
1. <a href="#how">How Does Horton Work?</a>
1. <a href="#example">Usage Example</a>


<a name="what"></a>
## What Is Horton?
Horton is an unintrusive Change Data Capture library for PostgreSQL databases, written in TypeScript. It exposes a straightforward interface to listen for data change events (e.g. INSERT / UPDATE / DELETE), allowing you to consume those events in near-realtime downstream.


<a name="problem"></a>
## What Problem Does Horton Solve?
Change Data Capture is mostly a solved problem using mature tools such as [Debezium](https://debezium.io). So why would you use Horton?

Debezium is an undoubtedly powerful and performant tool, however it does require a significant [infrastructure overhead](https://debezium.io/documentation/reference/stable/architecture.html). Setting up Debezium requires configuring and opening replication slots, setting up a source connector, an Apache Kafka cluster, and sink connectors. 

While less performant at scale, Horton removes all of these dependencies in favour of a solution exclusively utilizing the common query interface. Particularly for smaller projects this enables near-realtime Change Data Capture without having to manage a massive infrastructure overhead.

<a name="how"></a>
## How Does Horton Work?
Most of Horton revolves around a central `Queue Table`. After initializing and connecting Horton, it creates `Triggers` on all tables for which listeners have been configured.  
These `Triggers` execute after every INSERT / UPDATE / DELETE statement (as configured), and append a row to the `Queue Table` containing minimal information about the operation that took place. Every time a row is appended to the `Queue Table`, the RDBMS notifies Horton— additionally, a periodic reconciliation job runs alongside this mechanism to make sure all queued rows are processed, even if a notification is missed.

[![](https://mermaid.ink/img/pako:eNp1ktFOwzAMRX8l8vP2AxVCYhoSSAzB2jeCpqxx10hpXFIHNG37d5KWsY6NPCXOPXau4x2UpBEyqCx9lbXyLIqZdNKJuLqw3njV1kLCcj5b5BKGeFraeCzZkBvpe4YaXLFaW3yTkFPwJYoiHSW8n1Q1eSa3-ggYTuqHPiheU3DEXMstptPbfeHNZoO-E4_P-f2yEMYx7a-kHhKg01d8Depk7FRmQPETHa-s6Rgd-r-30Ty50tjxzUBgY5iP4VFR1bbWlCq1LHq9O51-G3P58nObjthUP9DR57_kTUJf0BvSEbF2K1qytjvnLl7WF5Tw1LvuBJOEIwETaNA3yug4LbtESuAam_hJWdxqrFSwnDp5iFIVmPKtKyFjH3ACodWKcW5UbHwDWaVsF6OoDZNfDBPYD-LhG7dF3ko?type=png)](https://mermaid.live/edit#pako:eNp1ktFOwzAMRX8l8vP2AxVCYhoSSAzB2jeCpqxx10hpXFIHNG37d5KWsY6NPCXOPXau4x2UpBEyqCx9lbXyLIqZdNKJuLqw3njV1kLCcj5b5BKGeFraeCzZkBvpe4YaXLFaW3yTkFPwJYoiHSW8n1Q1eSa3-ggYTuqHPiheU3DEXMstptPbfeHNZoO-E4_P-f2yEMYx7a-kHhKg01d8Depk7FRmQPETHa-s6Rgd-r-30Ty50tjxzUBgY5iP4VFR1bbWlCq1LHq9O51-G3P58nObjthUP9DR57_kTUJf0BvSEbF2K1qytjvnLl7WF5Tw1LvuBJOEIwETaNA3yug4LbtESuAam_hJWdxqrFSwnDp5iFIVmPKtKyFjH3ACodWKcW5UbHwDWaVsF6OoDZNfDBPYD-LhG7dF3ko)

<a name="example"></a>
## Usage Example
```typescript
import horton from '@horton/core';

import mailer from './utils/mailer';

const horton = new Horton({
  connectionOptions: { ... },
  tableListeners: { 
    users: {
      operations: [ 'INSERT', 'UPDATE' ],
      recordColumns: [ 'username', 'email', 'first_name', 'password' ],
    },
  },
});

horton.on('users:INSERT', async event => {
  const { first_name, email } = event.current;

  await mailer.send({
    email,
    subject: `Welcome, ${first_name}!`,
    body: `Welcome to our revolutionary SaaS startup!`,
  });
});

horton.on('users:UPDATE', async event => {
  const { username: oldUsername, password: oldPassword } = event.previousRecord;
  const { first_name, email, username: newUsername, password: newPassword } = event.currentRecord;

  if(oldUsername !== newUsername) {
    await mailer.send({
      email,
      subject: `You changed your username`,
      body: `Hello ${first_name},\nYou changed your username from ${oldUsername} to ${newUsername}`,
    });
  }

  if(oldPassword !== newPassword) {
    await mailer.send({
      email,
      subject: `You changed your password`,
      body: `Hello ${first_name},\nYou changed your password`,
    });
  }
});
```
