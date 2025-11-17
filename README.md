# Event-Driven Architecture (EDA)

This repository contains documentation and diagrams related to Event-Driven Architecture concepts and patterns.

## Overview

Event-Driven Architecture (EDA) is a software architecture pattern that promotes the production, detection, consumption of, and reaction to events. This repository includes visual representations and documentation of key EDA concepts.

## Diagram

The following diagram illustrates various EDA concepts including:

- **CAP Theorem** (Consistency, Availability, Partition Tolerance)
- **ACID** properties (Atomic, Consistent, Isolated, Durable)
- **BASE** principles (Basically Available, Soft-state, Eventually consistent)
- **Message Delivery Semantics** (At-most-once, At-least-once, Exactly-once)
- **Consumer Groups** and message processing patterns
- **Event/Command** patterns
- **Messaging Systems** architecture

![EDA Diagram](EDA.svg)

## Files

- `EDA.svg` - SVG diagram of Event-Driven Architecture concepts
- `EDA.excalidraw` - Source Excalidraw file (can be edited with [Excalidraw](https://excalidraw.com/))

## Key Concepts

### Message Delivery Semantics

- **At-most-once**: Messages are delivered at most once, but may be lost
- **At-least-once**: Messages are guaranteed to be delivered, but may be duplicated
- **Exactly-once**: Messages are delivered exactly once (most complex to achieve)

### Duplication Handling

- **Idempotent Producer**: Ensures messages are sent idempotently
- **Idempotent Consumer**: Processes messages idempotently
- **Explicit Deduplication**: Uses semantic deduplication mechanisms

### CAP Theorem

In distributed systems, you can only guarantee two out of three:
- **Consistency**: All nodes see the same data simultaneously
- **Availability**: System remains operational
- **Partition Tolerance**: System continues despite network partitions

### ACID vs BASE

- **ACID**: Traditional database properties ensuring strong consistency
- **BASE**: Alternative approach prioritizing availability and eventual consistency

## License

This documentation is provided for educational purposes.

