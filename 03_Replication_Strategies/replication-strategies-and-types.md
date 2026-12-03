# Replication Strategies and Types

Replication strategies define how data is copied, transferred, and maintained across multiple database locations.

## 1. Primary-Replica Replication

In this strategy, one database acts as the primary database and handles write operations. Other databases maintain copies of the data.

**Example:** Mumbai handles customer updates, while Delhi and Bengaluru maintain replicas.

## 2. Multi-Primary Replication

In this strategy, multiple database locations can accept write operations.

Changes made at different locations are replicated to other locations. Conflict-resolution mechanisms may be required when concurrent updates affect the same data.

**Example:** Different regional branches update their local databases.

## 3. Active-Passive Replication

One database actively handles requests, while another database remains available as a standby replica.

The standby database can take over if the active database fails.

**Example:** A primary data center handles banking transactions while a secondary center is prepared for disaster recovery.

## 4. Active-Active Replication

Multiple database locations actively serve requests at the same time.

This can improve availability and regional performance, but requires careful conflict handling and consistency management.

**Example:** An international e-commerce application serving customers from different regions.

## Other Types of Replication

- **Full Replication:** A complete copy of the database is maintained at each participating location.
- **Partial Replication:** Only selected data is replicated to particular locations.
- **Selective Replication:** Specific tables, records, or database changes are chosen for replication.

## Conclusion

The selection of a replication strategy depends on application requirements, consistency, availability, performance, and infrastructure cost.
