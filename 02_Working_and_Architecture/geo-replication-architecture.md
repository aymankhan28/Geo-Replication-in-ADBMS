# Geo-Replication Architecture

## 1. Overview

The diagram illustrates a geo-replication architecture in which a primary database is located in the United States, while replica databases are distributed across different geographical locations, including the United Kingdom, Singapore, Brazil, South Africa, and Australia.

The purpose of this architecture is to maintain copies of data in multiple geographical regions. This improves data availability, supports disaster recovery, and helps provide access to data from different locations.

## 2. Components of the Architecture

### Primary Database – United States

- The United States contains the primary database.
- It acts as the main database in this architecture.
- Data updates and write operations are handled by the primary database.
- Changes made to the primary database are replicated to the other locations.

### Replica Databases

The architecture contains five replica databases:

1. **United Kingdom:** Maintains a replicated copy of the primary database.
2. **Singapore:** Stores replicated data for the Asia-Pacific region.
3. **Brazil:** Maintains a copy of the data in South America.
4. **South Africa:** Stores replicated data in the African region.
5. **Australia:** Maintains a copy of the data in the Australian region.

These replicas receive updates from the primary database and maintain copies of its data.

## 3. Working Mechanism

1. The primary database in the United States receives data updates.
2. The changes are sent to the replica databases located in different countries.
3. Each replica applies the received updates to maintain a copy of the primary database.
4. Users and applications may access suitable regional replicas for read operations, depending on the database configuration.
5. If the primary database becomes unavailable, an eligible replica may be promoted to become the new primary through a failover process.

## 4. Advantages of This Architecture

- **High Availability:** Data copies are maintained in multiple geographical locations.
- **Disaster Recovery:** Replicas can help restore database services if a region experiences a failure.
- **Geographical Distribution:** Data is available across different regions.
- **Improved Read Performance:** Regional replicas may serve read requests closer to users.
- **Fault Tolerance:** Failure of one database location does not necessarily make all replicated data unavailable.

## 5. Conclusion

Geo-replication distributes database copies across geographically separated locations. In this architecture, the United States acts as the primary database, while the United Kingdom, Singapore, Brazil, South Africa, and Australia act as replica locations. This approach supports high availability, disaster recovery, and geographically distributed data access.
