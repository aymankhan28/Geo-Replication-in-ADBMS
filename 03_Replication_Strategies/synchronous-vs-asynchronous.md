# Synchronous vs. Asynchronous Replication

Geo-replication mainly uses two approaches to transfer data between geographically distributed databases.

## 1. Synchronous Replication

In synchronous replication, a database write waits for acknowledgment from the required replica or replicas before being confirmed to the application.

### Working
1. The application sends a write request.
2. The primary database processes the request.
3. The update is sent to the required replica.
4. The replica acknowledges the update.
5. The primary confirms the transaction.

### Advantages
- Stronger consistency guarantees.
- Lower risk of losing acknowledged updates under the configured failure assumptions.
- Suitable for critical transactions.

### Disadvantages
- Higher transaction latency.
- Performance depends on network speed.
- Remote network failures can delay or prevent writes.

## 2. Asynchronous Replication

In asynchronous replication, the primary database confirms a write without waiting for the replica to acknowledge it. Replication happens afterward.

### Working
1. The application sends a write request.
2. The primary database processes and commits the update.
3. The application receives confirmation.
4. The update is transferred to replica databases.
5. Replicas apply the changes later.

### Advantages
- Faster response time for writes.
- Better tolerance of network delays.
- Suitable for geographically distributed systems.

### Disadvantages
- Replicas may temporarily contain outdated data.
- Recent updates may be lost if the primary fails before replication.
- Replication lag may occur.

## Comparison Table

| Parameter |                                         Synchronous |                                                 Asynchronous |

| Acknowledgment |                   Waits for required replica acknowledgment |                                   Does not wait |
| Consistency |                              Stronger guarantees possible |                               Temporary inconsistency possible |
| Write latency |                                   Generally higher |                                             Generally lower |
| Data loss risk |                      Lower under configured assumptions |                                  Higher during failures |
| Network dependency |                               More sensitive |                                               Less sensitive |
| Usage |                                         Critical transactions |                              Distributed read workloads and recovery replicas |

## Conclusion

Synchronous replication is useful when stronger consistency and reduced data-loss risk are important. Asynchronous replication is useful when performance and geographical distance are major considerations.
