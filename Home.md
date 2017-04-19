Welcome to the Eventualize wiki!

# Immediate Goals

- Snapshoting
  - Snapshot intervals
  - Load from old snapshots (this can not be supported very good by EventStore)
- Conflict resolution
- Simpler Configuration
- Materialization
  - Progress for different materializers must be saved
  - When materializing stuff the materialization process must be indempotent
- Think about upgrades of snapshot types and event types over lifetime.

# Materialization

In the first step only provide simple aggregate materialization in an SQL server.
Complex materialization can then be done using (materialized) views of the SQL server.
