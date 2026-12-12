# Chapter 137 - Use Database Transactions and Migrations

| Previous: [Chapter 136 - Queue Background Jobs and Cache Results](./136-queue-background-jobs-and-cache-results.md) | [Course home](../README.md) | Next: [Chapter 138 - Profile and Diagnose Node.js Applications](./138-profile-and-diagnose-nodejs.md) |

**Section:** Database applications and production operations  
**Prerequisites:** SQL tables, parameterized queries, connection pools, and JavaScript promises  
**Core idea:** Transactions keep a group of related data changes consistent; migrations record how a database schema changes over time.

## 1. Why transactions matter

Suppose a bank transfer subtracts money from one account and adds it to another. If the first update succeeds and the second fails, the database must not keep only half of the transfer. A transaction groups both changes: commit them together on success, or roll them back on failure.

The usual transaction flow is:

1. Acquire one database connection.
2. Begin the transaction.
3. Execute all related statements on that same connection.
4. Commit only after every required statement succeeds.
5. Roll back on failure and always release the connection.

## 2. Make a safe transfer with MySQL

Install the driver with `npm install mysql2`. Store credentials in environment configuration. This example stores cents as integers to avoid ordinary floating-point rounding in a money calculation.

```js
import mysql from "mysql2/promise";

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  connectionLimit: 10
});

export async function transferCents(fromId, toId, cents) {
  if (!Number.isSafeInteger(cents) || cents <= 0) {
    throw new RangeError("cents must be a positive safe integer");
  }
  if (fromId === toId) {
    throw new Error("source and destination must differ");
  }

  const connection = await pool.getConnection();
  try {
    await connection.beginTransaction();

    const [debit] = await connection.execute(
      `UPDATE accounts
       SET balance_cents = balance_cents - ?
       WHERE id = ? AND balance_cents >= ?`,
      [cents, fromId, cents]
    );
    if (debit.affectedRows !== 1) {
      throw new Error("source account is missing or has insufficient funds");
    }

    const [credit] = await connection.execute(
      `UPDATE accounts
       SET balance_cents = balance_cents + ?
       WHERE id = ?`,
      [cents, toId]
    );
    if (credit.affectedRows !== 1) {
      throw new Error("destination account does not exist");
    }

    await connection.commit();
  } catch (error) {
    try {
      await connection.rollback();
    } catch (rollbackError) {
      console.error("Rollback failed:", rollbackError.message);
    }
    throw error;
  } finally {
    connection.release();
  }
}
```

Both statements use the same connection. Using separate pool queries could send each statement to a different connection and break the transaction boundary. For currency values that exceed JavaScript's safe integer range, use a decimal-safe representation or keep arithmetic in the database with an appropriate exact numeric type.

## 3. Treat concurrency and failures carefully

The conditional debit prevents a balance from going below zero for this update. A transaction does not automatically solve every race condition: choose appropriate constraints and isolation behavior for the invariant, check affected row counts, and consider locks for more complex workflows. Keep transactions short; do not call a slow remote service while holding database locks.

Some databases may lose the connection while the client is waiting for a commit response. The client may not know whether the database committed. For important workflows, use a transaction identifier or idempotency key and query the recorded outcome before retrying the whole operation.

## 4. Understand database migrations

A migration is a versioned, reviewed change to tables, indexes, constraints, or stored database structures. Instead of changing production by hand, keep ordered migration files in source control and record which versions have been applied.

Example migration files:

```sql
-- migrations/001-create-accounts.up.sql
CREATE TABLE accounts (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  owner_id BIGINT NOT NULL,
  balance_cents BIGINT NOT NULL DEFAULT 0,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT chk_accounts_balance CHECK (balance_cents >= 0)
) ENGINE=InnoDB;
```

```sql
-- migrations/001-create-accounts.down.sql
DROP TABLE accounts;
```

The `.down.sql` file shows a possible reversal for a development database. Dropping a production table can destroy user data, so never run a destructive down migration without an explicit recovery plan and verified backup. Many production changes are safer to roll forward with a corrective migration.

## 5. Track migration versions

A migration system typically has a table similar to this:

```sql
CREATE TABLE schema_migrations (
  version VARCHAR(100) PRIMARY KEY,
  applied_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;
```

The migration command should find unapplied files in a stable order, run each migration once, and record its version. A web server should not independently run migrations every time each instance starts; use a controlled deployment job with a single migration runner and a database account limited to the required changes.

Use a well-maintained migration tool for a real application. A home-grown runner must handle ordering, partial failures, locking, duplicate execution, and concurrent deploys. Do not assume every schema change can be wrapped atomically: in MySQL, many DDL statements implicitly commit. A process can fail after a DDL statement but before recording the migration, so operators need a documented inspect-and-repair path.

## 6. Roll out schema changes safely

For a service that must keep running during deployment, prefer an expand-and-contract sequence:

1. **Expand:** Add a nullable column or a new table while old code still works.
2. **Deploy compatible code:** Write both forms or read the new field with a safe fallback.
3. **Backfill:** Populate old rows in bounded batches and track progress.
4. **Switch reads:** Confirm the new field is complete and make new code rely on it.
5. **Contract later:** Remove the old field only after all old application instances are gone and a backup/recovery plan is ready.

Large index creation and table rewrites can affect availability. Test migrations against production-sized data, estimate runtime and lock behavior, take a recoverable backup, and schedule risky work intentionally.

## Solved questions

1. **Why use one connection for a transaction?** The database associates the transaction with that connection; statements sent through other pooled connections are outside it.
2. **What should happen if the destination account update fails?** Roll back the debit and rethrow or safely report the error.
3. **Why should a migration run as a controlled deployment step?** Multiple application instances starting simultaneously could race to apply the same change or block each other.
4. **Can every MySQL schema migration be assumed atomic?** No. Many DDL statements implicitly commit, so a failure can leave a partial schema change that needs inspection and recovery.
5. **Why add a column before removing the old one?** A staged rollout keeps old and new application versions compatible during deployment and gives time to backfill and verify data.

## Exercises with solved answers

### Exercise 1

The debit succeeds but the destination account id is invalid. What is the correct outcome?

**Solution:** Roll back the transaction. The source balance must return to its original value because the transfer did not complete.

### Exercise 2

Why can a rollback file be dangerous in production?

**Solution:** A rollback may drop a table or discard data written after the migration. Review its data loss, take verified backups, and prefer a corrective forward migration when appropriate.

### Exercise 3

Your new code requires a `timezone` column, but the old app version still runs during rollout. What sequence is safer?

**Solution:** Add the column in an expand migration, deploy code that tolerates both old and new data, backfill values, switch reads after verification, and remove obsolete fields only in a later contract migration.

## Coding challenge: Transfer funds and record a migration plan

Implement a transfer that cannot debit more than the available balance. Then plan a safe schema change that adds an optional `nickname` to accounts.

**Solved solution:** Use the transaction structure in `transferCents`: validate the amount, conditionally debit with `balance_cents >= ?`, verify both affected-row counts, commit on success, roll back on any error, and release in `finally`. For `nickname`, first add a nullable column, deploy code that can read both old and new rows, backfill only if required, verify the result, and add stricter constraints in a later migration if the product requirement calls for them.

## Common mistakes

- Using different pooled connections for statements in one transaction.
- Forgetting rollback or connection release when an error occurs.
- Holding locks while waiting for a network service.
- Retrying a transaction blindly after an uncertain commit result.
- Editing production schema manually without recording a migration.
- Assuming schema changes are atomic or that every migration has a safe automatic down path.
- Removing old columns in the same release that introduces replacements.

## Key takeaways

- Transactions protect related data changes as one unit.
- Use a single connection, check results, roll back errors, and release resources.
- Migrations make schema history reviewable and repeatable.
- Plan for MySQL DDL behavior, partial failures, data backfills, and compatible deployments.

| Previous: [Chapter 136 - Queue Background Jobs and Cache Results](./136-queue-background-jobs-and-cache-results.md) | [Course home](../README.md) | Next: [Chapter 138 - Profile and Diagnose Node.js Applications](./138-profile-and-diagnose-nodejs.md) |

## References

- [Knex migrations and transactions](https://knexjs.org/guide/migrations.html)
