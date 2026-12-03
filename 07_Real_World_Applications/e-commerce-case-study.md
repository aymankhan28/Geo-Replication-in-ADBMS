# E-Commerce Case Study Using Geo-Replication

## Introduction

An e-commerce platform allows customers to browse products, add items to shopping carts, place orders, and make online payments.

Such platforms may serve customers from different geographical regions. Geo-replication can help support regional availability and disaster recovery.

## Scenario

Consider a hypothetical e-commerce company named ShopWorld operating in India.

It maintains three database locations:

- Mumbai – Primary Database
- Delhi – Regional Replica
- Bengaluru – Regional Replica

## Working

1. A customer visits the ShopWorld website.
2. The application connects to an appropriate regional database or database service.
3. The customer browses product information.
4. The customer places an order.
5. The order is processed and committed in the authoritative database.
6. Relevant database changes are replicated to other locations.
7. If one location fails, the disaster recovery system can redirect services to another suitable location.

## Example Situation

A customer in Delhi places an order for a mobile phone.

The order information is stored in the authoritative database. The changes are replicated to other database locations according to the configured replication strategy.

If the Mumbai data center becomes unavailable, the organization can activate an eligible replica according to its recovery plan.

## Benefits

1. Improved regional data availability.
2. Better access to replicated product information.
3. Disaster recovery support.
4. Reduced dependence on a single data center.
5. Better support for geographically distributed customers.

## Challenges

- Maintaining correct inventory information.
- Preventing duplicate orders.
- Managing simultaneous product updates.
- Handling payment consistency.
- Managing replication lag.

## Conclusion

Geo-replication helps e-commerce platforms improve availability and regional access. However, inventory, payments, and order processing require careful consistency and transaction management.
