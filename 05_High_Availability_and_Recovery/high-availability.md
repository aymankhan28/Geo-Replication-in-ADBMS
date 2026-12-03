# High Availability and Disaster Recovery

## High Availability

High availability is the ability of a database system to remain operational and accessible with minimal downtime.

Geo-replication supports high availability by maintaining database copies at different geographical locations.

### How Geo-Replication Supports High Availability

1. Maintains multiple database copies.
2. Provides alternative locations during failures.
3. Supports failover to another database.
4. Helps reduce service interruptions.
5. Supports access from different regions.

## Disaster Recovery

Disaster recovery refers to the procedures used to restore database services and data after major failures.

Examples include:
- Natural disasters.
- Data center failures.
- Hardware failures.
- Power outages.
- Major network interruptions.

## Important Disaster Recovery Terms

**RPO (Recovery Point Objective):** The maximum acceptable amount of data loss measured in time.

**RTO (Recovery Time Objective):** The maximum acceptable time required to restore services.

## Example

Suppose an organization has:
- RPO = 5 minutes.
- RTO = 30 minutes.

This means the organization aims to recover with no more than five minutes of data loss and restore services within thirty minutes.

## Conclusion

Geo-replication helps organizations maintain business continuity by providing geographically distributed database copies and recovery options.
