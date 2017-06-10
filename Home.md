Unidirectional sync into a PostgreSQL database with configurable transformations.

## MySQL

Convert "row" data to insert/update/delete as necessary.
- Identify using all supplied attributes during update/delete

Convert DDL as it arrives.

Replication position/state not kept on source. Record binlog position during/within the transaction that applies change.
```sql
/* begin  */ BEGIN;
/* insert */ INSERT ...;
/* update */ UPDATE ...;
/* commit */ UPDATE binlog position; COMMIT;
```

## PostgreSQL

RDS has only [`test_decoding`](https://www.postgresql.org/docs/current/static/test-decoding.html) output plugin.