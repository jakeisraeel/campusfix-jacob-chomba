
# CampusFix – Requirements Traceability

This document maps the use cases in the CampusFix Use Case Diagram to the functional requirements in `week3/srs-draft.md`. It provides traceability in both directions.

## Part A: Use Cases to Functional Requirements

| Use Case ID | Use Case Name | Related Functional Requirement(s) |
|---|---|---|
| UC1 | Report Facility Problem | FR-01, FR-02, FR-03, FR-04 |
| UC2 | Review Maintenance Request | FR-07 |
| UC3 | Prioritize Maintenance Request | FR-05 |
| UC4 | Assign Maintenance Request | FR-06 |
| UC5 | View Maintenance Requests | FR-07 |
| UC6 | Update Request Status | FR-08 |
| UC7 | Record Problem Resolution | FR-09 |
| UC8 | Close Maintenance Request | FR-10 |
| UC9 | Track Unresolved Requests | FR-11 |
| UC10 | Track Request Waiting Time | FR-12 |
| UC11 | Identify Urgent Problems | FR-13 |
| UC12 | Identify Recurring Problems | FR-14 |
| UC13 | Monitor Response Times | FR-15 |

## Part B: Functional Requirements to Use Cases

| Functional Requirement | Requirement Description | Related Use Case(s) | Coverage |
|---|---|---|---|
| FR-01 | Report a Problem | UC1 | Covered |
| FR-02 | Record a Maintenance Request | UC1 | Covered |
| FR-03 | Store Problem Information | UC1 | Covered |
| FR-04 | Identify the Reported Problem | UC1 | Covered |
| FR-05 | Prioritize Requests | UC3 | Covered |
| FR-06 | Assign Responsibility | UC4 | Covered |
| FR-07 | View Maintenance Requests | UC2, UC5 | Covered |
| FR-08 | Update Request Status | UC6 | Covered |
| FR-09 | Record Resolution | UC7 | Covered |
| FR-10 | Close a Request | UC8 | Covered |
| FR-11 | Track Unresolved Problems | UC9 | Covered |
| FR-12 | Track Waiting Time | UC10 | Covered |
| FR-13 | Identify Urgent Problems | UC11 | Covered |
| FR-14 | Identify Recurring Problems | UC12 | Covered |
| FR-15 | Monitor Maintenance Response | UC13 | Covered |

## Traceability Observations

All 15 functional requirements in the Week 3 SRS are represented in the Week 4 use case model. Each use case is mapped to at least one functional requirement.

The initial system increment focuses on reporting, recording, assigning, tracking request status, recording resolution, and closing maintenance requests. The remaining monitoring and analysis requirements provide functionality that can be developed in later increments.

The SRS identifies students and staff as users who report facility problems, maintenance personnel as users who handle requests, and university management as stakeholders who monitor maintenance activities and unresolved problems. The exact responsibility for reviewing and prioritizing requests should be clarified as the requirements are refined.
