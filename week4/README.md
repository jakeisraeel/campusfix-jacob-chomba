
# CampusFix – Week 4: Use Case Model

## 1. Overview

This folder contains the Week 4 use-case model for the CampusFix university facilities maintenance system.

The use-case model illustrates how students, university staff, maintenance personnel, and university management interact with CampusFix to support the reporting and management of facility maintenance problems.

## 2. Use Case Diagram

The following diagram illustrates the main actors, the CampusFix system boundary, and the use cases supported by the system.

![CampusFix Use Case Diagram](use-case-diagram.png)

## 3. Use Case Descriptions

Detailed descriptions of three important use cases are provided in:

- `use-case-descriptions.md`

The descriptions cover reporting a facility problem, reviewing a maintenance request, and closing a resolved maintenance request. Each includes actors, goals, preconditions, main success flows, alternative flows, and postconditions.

## 4. Requirements Traceability

The file `traceability.md` maps the use cases to the functional requirements in the Week 3 Software Requirements Specification.

The mapping is provided in both directions:
- Use cases to functional requirements.
- Functional requirements to use cases.

## 5. Reflection

Developing the use-case diagram helped me understand how different users interact with the CampusFix system. The diagram made the relationship between reporting a facility problem and the subsequent maintenance process clearer. It also showed that the system supports more than reporting, including prioritization, assignment, status updates, resolution, and monitoring. Modelling the actors revealed that some responsibilities, particularly reviewing and prioritizing requests, need to be clarified further in the requirements. The traceability exercise helped confirm that the functional requirements are represented in the use-case model.

## 6. Changes to the Week 3 SRS

No direct changes have been made to the Week 3 SRS. However, the use-case modelling identified the need to clarify which authorized user or personnel member is responsible for reviewing, prioritizing, and assigning maintenance requests. This clarification can be considered during the next requirements refinement.
