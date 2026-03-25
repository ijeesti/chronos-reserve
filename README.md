# 🏗️ chronos-reserve  
###### | High-Concurrency Booking Engine | .NET 10 | Tactical DDD | AI-RAG | SQL | Redis | Logging | Event-Driven | Reliability & Observability at Scale

## Overview 

Chronos-Reserve is a production-grade transactional engine designed to solve the "Double-Booking" problem in high-scale rental platforms. Built with .NET 10, it demonstrates advanced distributed systems patterns, ensuring absolute data consistency and sub-millisecond availability checks.

### Key Challenges Solved

1. **Zero-Collision Concurrency**
The Problem: Race conditions when thousands of users hit the same property.The Solution: Distributed Lease Pattern using Redis (RedLock). Surgical locking on {PropertyId}:{DateRange} ensures 100% consistency without database contention.
2. **High-Throughput Availability**
The Problem: Complex SQL date-overlap queries slowing down the search.The Solution: CQRS with a high-speed Redis Bitmask read-model. Availability checks are performed in $O(1)$ time, bypassing relational bottlenecks.
3. **AI-Powered "Smart Pivot"The Problem:**
 Customer friction and lost revenue upon booking failure.The Solution: RAG (Retrieval-Augmented Generation) via Semantic Kernel. The system analyzes conflicts and suggests the most relevant available alternatives in real-time.

## 🏛️ Architecture
Following Clean Architecture and Tactical DDD 
- **BuildingBlocks**: Contains entities, value objects, and aggregate roots shared across services.
- **Booking.API**: Handles core transactional logic including domain, application, infrastructure, and API layers.
- **Diagnostic.AI**: Handles retrieval-augmented generation (RAG) intelligence, logging, and analysis.


## 📂 Folder Structure

| Folder | Description |
|--------|------------|
| src/BuildingBlocks | Shared Kernel: Entity, ValueObject, AggregateRoot |
| src/Services/Booking.API | Core Transactional Engine |
| src/Services/Booking.API/Domain | Pure Business Logic (Entities, Value Objects) |
| src/Services/Booking.API/Application | MediatR Commands, Orchestration, DTOs |
| src/Services/Booking.API/Infrastructure | Redis Lock, EF Core, Outbox Pattern |
| src/Services/Booking.API/API | Minimal APIs, Auth, OpenTelemetry |
| src/Services/Diagnostic.AI | RAG Intelligence & Log Analysis |

###  🛠️ Tech Stack
*  Runtime: .NET 10 (C# 14)
*  Distributed Lock: Redis (RedLock.net)
*  Persistence: SQL Server (Outbox Pattern)
*  AI Orchestration: Microsoft Semantic Kernel
*  Observability: OpenTelemetry + Jaeger

### 👨‍💼 Professional Standards
*  Designed by a Technical Lead with 15+ years of experience, focusing on
*  Maintainability: Strict separation of concerns
*  Reliability: Idempotent event handling.
*  Legal Compliance: Automated PII masking for AI-processed logs.
*  📜 LicenseMIT © 2026

