# CampusFix – Architecture and Design Rationale

## 1. System Overview

CampusFix is a university facilities maintenance system designed to allow students and staff to report facility problems. Maintenance personnel use the system to receive requests, manage maintenance work, update statuses and record resolutions. University management uses maintenance information to monitor activities and unresolved problems. The system boundary contains the user interface, application components and maintenance request data storage. Students, Staff, Maintenance Personnel and University Management are external actors who interact with the system.

## 2. Constraints

The architecture is influenced by the following constraints:

1. **Technical constraint:** CampusFix is initially a prototype, and the Week 3 SRS does not prescribe a specific programming language, database or technology platform. Therefore, the architecture uses technology-independent components to avoid unnecessary dependence on a particular technology.

2. **Organisational constraint:** The project is an individual semester assignment with limited development time and resources. Therefore, a manageable layered architecture is preferred over a complex distributed system.

3. **Project scope constraint:** The initial system increment focuses on reporting, recording, assigning, tracking, resolving and closing maintenance requests. Advanced monitoring features can be developed in later increments.

4. **Privacy and access constraint:** Maintenance requests may contain reporter and personnel information. Access must therefore be restricted according to user roles, as required by the security requirement. No specific institutional privacy policy or legal standard was identified in the SRS, so formal compliance requirements must be confirmed.

## 3. Architecture Diagram

The CampusFix system uses the Layered Architecture pattern. The components are organized into presentation, application and data layers.

![CampusFix Layered Architecture](architecture-diagram.png)

The presentation layer provides the interface through which users interact with the system. The application layer handles access control, maintenance requests, prioritization, assignment, workflow and monitoring. The data layer stores and retrieves maintenance request information.

The diagram uses rectangular boxes for components, grouped areas for architectural layers and labelled arrows for information exchanged between components. External actors are outside the CampusFix system boundary.

## 4. Pattern Choice

### Pattern: Layered Architecture

| Field | Description |
|---|---|
| Pattern | Layered Architecture |
| How it appears in my design | The system is divided into presentation, application and data layers. Each layer has responsibilities that support the maintenance request process. |
| Why it fits my requirements and constraints | It separates user interaction, business processing and data storage. This supports maintainability, security and the limited scope of the semester prototype. |
| Advantages I am relying on | Easier organization, simpler maintenance, separation of responsibilities and easier modification of individual components. |
| Disadvantages I am accepting | Communication between layers may introduce additional processing, and the application layer may become a bottleneck as the system grows. |
| One alternative I considered and why I rejected it | Microservices Architecture was considered, but it would introduce additional deployment, communication and maintenance complexity that is unnecessary for the initial prototype. |

## 5. Components

| Component | Its one job | Use cases it supports | Requirements it supports |
|---|---|---|---|
| User Interface Component | Provides screens and forms through which users interact with CampusFix. | UC1, UC2, UC5, UC6, UC7, UC8 | FR-01, FR-07, FR-08, NFR-01 |
| Access Control Component | Checks user roles and permissions before allowing access to system functions and information. | UC1–UC13 | FR-07, NFR-04 |
| Request Management Component | Records, stores, retrieves and displays maintenance requests. | UC1, UC2, UC5, UC9 | FR-01, FR-02, FR-03, FR-04, FR-07, FR-11, NFR-03, NFR-07 |
| Prioritization and Assignment Component | Supports request prioritization and assignment to responsible maintenance personnel. | UC3, UC4 | FR-05, FR-06 |
| Maintenance Workflow Component | Manages request status updates, resolution information and request closure. | UC6, UC7, UC8 | FR-08, FR-09, FR-10, NFR-03, NFR-07 |
| Monitoring and Reporting Component | Identifies unresolved, urgent and recurring problems and supports waiting-time and response-time monitoring. | UC9, UC10, UC11, UC12, UC13 | FR-11, FR-12, FR-13, FR-14, FR-15 |
| Maintenance Request Repository | Provides persistent storage and retrieval of maintenance request information. | UC1–UC13 | FR-02, FR-03, FR-08, FR-09, FR-11, FR-12, FR-14, FR-15, NFR-03, NFR-07 |

## 6. Non-Functional Requirements to Decisions

The following table explains how the architecture addresses all seven non-functional requirements in the Week 3 SRS.

| NFR | Requirement | Architectural decision and support |
|---|---|---|
| NFR-01 | Usability | The User Interface Component provides a separate presentation layer so that users can interact through organized forms and screens. |
| NFR-02 | Performance | The application components communicate through defined interfaces, while the repository provides a central point for retrieving request information. Actual response times must be verified during testing. |
| NFR-03 | Reliability | The Request Management Component and Maintenance Request Repository support consistent recording and retrieval of maintenance requests and status information. |
| NFR-04 | Security | The Access Control Component checks user roles and restricts access to functions and information. |
| NFR-05 | Maintainability | The layered architecture separates presentation, application processing and data storage, making components easier to modify independently. |
| NFR-06 | Availability | The architecture keeps the prototype simple and centralized. However, it does not yet provide redundancy or failover, so availability is not fully guaranteed. |
| NFR-07 | Data Integrity | The Maintenance Request Repository acts as the central storage point for request information and supports consistent updates to request records. |

## 7. Risks and Limits

1. **Single point of failure:** The central application and repository may affect the entire system if they become unavailable. The current design does not include backup servers or automatic failover.

2. **Performance limitations:** A centralized repository may experience slower responses if the number of maintenance requests and users increases significantly. Database optimization and performance testing will be required.

3. **Limited integration:** The current architecture does not include external systems such as university identity services, email notifications or other maintenance platforms. These may require additional components in future versions.

## 8. If Things Change

### Situation 1: Ten Times More Users

If the number of users increases tenfold, the User Interface Component could be supported by multiple application instances. The Maintenance Request Repository may require indexing, query optimization and improved database capacity. The Monitoring and Reporting Component may also need more efficient data retrieval.

The main responsibilities of the existing components would remain the same, but their capacity and deployment would change.

### Situation 2: Introduction of an Email Notification System

If CampusFix needs to send email notifications to users, a new Notification Component would be added to the application layer. The Maintenance Workflow Component would send status-change events to this new component, which would communicate with an external email service.

The presentation layer, Request Management Component and Maintenance Request Repository would retain their existing responsibilities.

## Design and Requirements Clarifications

During architecture design, the responsibilities of reviewing, prioritizing and assigning requests were identified as areas requiring further clarification. The Week 3 SRS describes these activities but does not fully specify every responsible role.

The architecture therefore separates these activities into dedicated application components so that their responsibilities can be refined without redesigning the entire system.

The design also identifies role-based access as a security responsibility and recognizes that availability requires further work beyond the current prototype architecture.