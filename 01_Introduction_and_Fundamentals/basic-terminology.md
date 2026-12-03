# Basic Terminology of Geo-Replication

1. **Database Replication:** The process of creating and maintaining copies of data across multiple database servers.

2. **Primary Database:** The main database that accepts write operations in a primary-replica architecture.

3. **Replica Database:** A secondary copy of the database that receives replicated data from another database.

4. **Data Center:** A physical facility containing servers, storage systems, and networking equipment.

5. **Distributed Database:** A database whose data is stored across multiple connected locations.

6. **Replication Factor:** The number of copies of data maintained in a distributed system.

7. **Consistency:** The property that ensures database replicas provide data according to the system's consistency guarantees.

8. **Replication Lag:** The time difference between a data update on the source database and its availability on a replica.

9. **Failover:** The process of switching database operations to another server or location when the primary server fails.

10. **Fault Tolerance:** The ability of a system to continue operating despite certain failures.

11. **High Availability:** The ability of a system to remain accessible with minimal downtime.

12. **Disaster Recovery:** The process of restoring database services and data after a major failure.

13. **Synchronous Replication:** A replication method in which a write waits for acknowledgment from the required replica or replicas before being confirmed.

14. **Asynchronous Replication:** A replication method in which the source confirms a write without waiting for replicas to receive it.

15. **Data Center Failover:** Switching database services from one geographical data center to another.

## Conclusion

These terms form the foundation for understanding how geo-replicated databases operate and manage data across different geographical locations.
