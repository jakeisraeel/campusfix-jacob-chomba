
# CampusFix – Architecture Traceability

This document provides two-way traceability between the CampusFix architecture components, Week 4 use cases and Week 3 functional and non-functional requirements.

## Part A: Component to Requirements

This table identifies the use cases and requirements supported by each architecture component.

| Component | Use Cases Supported | Functional Requirements | Non-Functional Requirements |
|---|---|---|---|
| User Interface Component | UC1, UC2, UC5, UC6, UC7, UC8 | FR-01, FR-07, FR-08 | NFR-01 |
| Access Control Component | UC1–UC13 | FR-07 | NFR-04 |
| Request Management Component | UC1, UC2, UC5, UC9 | FR-01, FR-02, FR-03, FR-04, FR-07, FR-11 | NFR-02, NFR-03, NFR-07 |
| Prioritization and Assignment Component | UC3, UC4 | FR-05, FR-06 | NFR-05 |
| Maintenance Workflow Component | UC6, UC7, UC8 | FR-08, FR-09, FR-10 | NFR-03, NFR-07 |
| Monitoring and Reporting Component | UC9, UC10, UC11, UC12, UC13 | FR-11, FR-12, FR-13, FR-14, FR-15 | NFR-02, NFR-05 |
| Maintenance Request Repository | UC1–UC13 | FR-02, FR-03, FR-08, FR-09, FR-11, FR-12, FR-14, FR-15 | NFR-02, NFR-03, NFR-07 |

## Part B: Use Case to Component

This table identifies the architecture components responsible for handling each use case in the Week 4 diagram.

| Use Case ID | Use Case Name | Responsible Architecture Component(s) | Coverage |
|---|---|---|---|
| UC1 | Report Facility Problem | User Interface, Access Control, Request Management, Maintenance Request Repository | Covered |
| UC2 | Review Maintenance Request | User Interface, Access Control, Request Management | Covered |
| UC3 | Prioritize Maintenance Request | Prioritization and Assignment | Covered |
| UC4 | Assign Maintenance Request | Prioritization and Assignment, Maintenance Workflow | Covered |
| UC5 | View Maintenance Requests | User Interface, Access Control, Request Management | Covered |
| UC6 | Update Request Status | User Interface, Access Control, Maintenance Workflow | Covered |
| UC7 | Record Problem Resolution | User Interface, Access Control, Maintenance Workflow | Covered |
| UC8 | Close Maintenance Request | User Interface, Access Control, Maintenance Workflow | Covered |
| UC9 | Track Unresolved Requests | Request Management, Monitoring and Reporting | Covered |
| UC10 | Track Request Waiting Time | Monitoring and Reporting, Maintenance Request Repository | Covered |
| UC11 | Identify Urgent Problems | Monitoring and Reporting | Covered |
| UC12 | Identify Recurring Problems | Monitoring and Reporting, Maintenance Request Repository | Covered |
| UC13 | Monitor Response Times | Monitoring and Reporting, Maintenance Request Repository | Covered |

## Traceability Summary

All 13 use cases in the Week 4 diagram are assigned to one or more architecture components. Each component has a defined responsibility and supports at least one use case or requirement.

The Request Management Component and Maintenance Request Repository support the recording and retrieval of maintenance request information. The Maintenance Workflow Component supports the handling and completion of maintenance requests. The Monitoring and Reporting Component supports the monitoring and analysis activities.

No use case is currently marked as uncovered.

## Design Clarification

The architecture separates reviewing, prioritizing and assigning requests into identifiable responsibilities. However, the Week 3 SRS does not fully specify which user role is responsible for every activity. These responsibilities should be confirmed during requirements refinement.

The non-functional requirement mappings indicate the architectural decisions intended to support the requirements. Actual performance, reliability, security and availability must still be verified through implementation and testing.
