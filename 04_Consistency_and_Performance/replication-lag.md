# Replication Lag

Replication lag is the time delay between a change being committed on the source database and that change being applied or made visible on a replica.

## Example

Suppose a customer transfers ₹5,000 from one account to another.

The primary database records the transaction immediately. If the secondary database receives the update after four seconds, it experiences approximately four seconds of replication lag.

## Effects of Replication Lag

- Users may see outdated information.
- Reports may display old data.
- Applications may read inconsistent information from different locations.
- Disaster recovery may involve losing recent updates if they were not replicated.

## Monitoring Replication Lag

Database administrators monitor replication status, transaction logs, replication queues, and the time difference between source and replica updates.

## Conclusion

Monitoring replication lag is essential for maintaining database reliability and ensuring that replicas remain sufficiently up to date.
