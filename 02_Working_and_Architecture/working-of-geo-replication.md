## Working of Geo-Replication

Geo-replication works by maintaining copies of a primary database across multiple geographically distributed locations. The process takes place through the following steps:

**Step 1: Data Creation or Modification**

When a user or application performs an operation such as inserting, updating, or deleting data, the request is sent to the primary database located in the United States.

**Step 2: Transaction Processing**

The primary database processes the transaction and stores the changes. It acts as the main source of data for the replica databases.

**Step 3: Data Replication**

After processing the transaction, the changes are transmitted to the replica databases located in the United Kingdom, Singapore, Brazil, South Africa, and Australia.

**Step 4: Updating Replica Databases**

Each replica receives the changes and applies them to its local database. This keeps the replicas updated with the primary database. Depending on the replication method, updates may reach replicas immediately or after a short delay.

**Step 5: Read Operations**

Users and applications in different regions may retrieve data from nearby replica databases instead of always accessing the primary database. This can reduce read latency and distribute the workload, depending on the system configuration.

**Step 6: Failure Handling and Recovery**

If the primary database becomes unavailable, the system can initiate a failover process. An eligible replica can be promoted as the new primary database, and application traffic can be redirected to it. When the original primary becomes available again, it can be synchronized with the new primary according to the recovery procedure.

### Example

Suppose an e-commerce company operates in the United States, the United Kingdom, Singapore, Brazil, South Africa, and Australia.

When a customer places an order, the order information is stored in the primary database in the United States. The changes are then replicated to the databases in the other countries. Customers and applications in different regions may access nearby replicas for suitable read operations.

This helps the company maintain geographically distributed copies of its data, improve read performance, and support disaster recovery.
