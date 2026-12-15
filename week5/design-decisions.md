
# CampusFix – Architecture Design Decisions

This document records the main architectural decisions made during the design of CampusFix. Each decision explains the reason for the choice, alternatives considered, benefits and accepted trade-offs.

---

## Decision 1: Use Layered Architecture

**Decision:**

Use a Layered Architecture pattern consisting of presentation, application and data layers.

**Driven by:**

The non-functional requirements for maintainability and usability, together with the organisational constraint of developing the project individually within a limited semester period.

**Options considered:**

1. Layered Architecture.
2. Microservices Architecture.
3. Monolithic architecture without clearly separated layers.

**Chosen option and reasons:**

Layered Architecture was selected because it separates user interaction, application processing and data storage. Each layer has a defined responsibility, making the system easier to understand, develop and maintain.

Microservices would introduce unnecessary deployment and communication complexity for the current project. A monolithic design without clear separation could make future changes more difficult.

**Trade-off accepted:**

Communication between layers introduces additional processing. The design may also become less flexible if the application grows significantly.

**Requirements it supports:**

- NFR-01: Usability.
- NFR-05: Maintainability.

---

## Decision 2: Use a Central Maintenance Request Repository

**Decision:**

Use one central Maintenance Request Repository to store and retrieve maintenance request information.

**Driven by:**

The technical and organisational constraints of developing a manageable prototype with limited time and resources. The system must also maintain reliable and consistent request information.

**Options considered:**

1. A central maintenance request repository.
2. Separate databases for each application component.
3. Distributed storage across multiple services.

**Chosen option and reasons:**

A central repository was selected because all the application components need access to maintenance request information. Central storage makes it easier to manage request records, retrieve information and maintain consistency.

Separate databases and distributed storage would require additional synchronization and management work.

**Trade-off accepted:**

The repository may become a performance bottleneck as the number of users and maintenance requests increases. It is also a potential single point of failure.

**Requirements it supports:**

- FR-02: Recording maintenance requests.
- FR-03: Storing problem information.
- FR-08: Updating request status.
- FR-09: Recording resolution information.
- NFR-02: Performance.
- NFR-03: Reliability.
- NFR-07: Data Integrity.

---

## Decision 3: Introduce Role-Based Access Control

**Decision:**

Use an Access Control Component to check user roles and permissions before allowing access to CampusFix functions and information.

**Driven by:**

NFR-04: Security. Different actors, including students, staff, maintenance personnel and university management, have different responsibilities in the system.

**Options considered:**

1. Role-based access control.
2. Allowing all authenticated users to access the same functions.
3. Implementing separate access rules independently in every component.

**Chosen option and reasons:**

Role-based access control was selected because users should only access the functions and information appropriate to their responsibilities. A dedicated component provides a central place for checking permissions.

Allowing every user the same access would expose functions and information unnecessarily. Duplicating access rules across components would make security changes harder to maintain.

**Trade-off accepted:**

The system requires additional effort to define roles, permissions and access rules. Incorrect role configuration could also prevent legitimate users from accessing required functions.

**Requirements it supports:**

- NFR-04: Security.
- FR-07: Viewing maintenance requests.

---

## Summary of Decisions

| Decision | Main reason | Main trade-off |
|---|---|---|
| Layered Architecture | Maintainability and separation of responsibilities | Additional communication between layers |
| Central Maintenance Request Repository | Simpler data management and consistency | Potential bottleneck and single point of failure |
| Role-Based Access Control | Protection of information and system functions | Additional permission management |

