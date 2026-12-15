
# CampusFix – Use Case Descriptions

This document describes three important use cases in the CampusFix system. Each description explains the actors, goal, preconditions, main flow, alternative flows, and postconditions.

---

## UC1: Report Facility Problem

**Primary Actors:** Student, Staff

**Goal:** To report a facility problem so that it can be recorded and handled by the university.

**Preconditions:**
- The student or staff member can access the CampusFix system.
- A facility problem has been identified.

**Main Success Flow:**

1. The student or staff member opens the CampusFix system.
2. The system displays the facility problem reporting form.
3. The actor enters the problem details, including the facility location and problem description.
4. The system checks that all required information has been provided.
5. The actor submits the report.
6. The system records the maintenance request.
7. The system generates a unique request reference.
8. The system displays a confirmation message.

**Alternative Flows:**

- **4a. Required information is missing:** The system identifies the missing information and displays an error message. The actor provides the missing information and continues from Step 4.
- **4b. Possible duplicate report:** The system identifies a possible duplicate and asks the actor to confirm whether to continue. The actor may proceed with the report or cancel it.
- **5a. Actor cancels submission:** The system stops the submission and does not create a new maintenance request.

**Postconditions:**
- If successful, the maintenance request is recorded and has a unique reference.
- If cancelled, no new maintenance request is created.

---

## UC2: Review Maintenance Request

**Primary Actor:** Maintenance Personnel

**Goal:** To inspect a recorded maintenance request and understand the problem that needs attention.

**Preconditions:**
- A maintenance request has already been recorded in CampusFix.
- Maintenance personnel can access the system.

**Main Success Flow:**

1. The maintenance personnel member opens CampusFix.
2. The system displays the available maintenance requests.
3. The actor selects a maintenance request.
4. The system displays the request details, including the reported problem and location.
5. The actor reviews the information.
6. The actor identifies the action required to handle the request.

**Alternative Flows:**

- **3a. No maintenance requests are available:** The system displays a message indicating that there are no requests to review. The use case ends.
- **4a. Request information is incomplete:** The system displays the available information and indicates that some details are missing. The actor can seek clarification before proceeding.

**Postconditions:**
- The selected maintenance request has been reviewed.
- The request remains recorded in CampusFix.

---

## UC3: Close Maintenance Request

**Primary Actor:** Maintenance Personnel

**Goal:** To close a maintenance request after the reported facility problem has been resolved.

**Preconditions:**
- The maintenance request exists in CampusFix.
- The request has been assigned to maintenance personnel.
- The reported problem has been resolved.

**Main Success Flow:**

1. The maintenance personnel member opens CampusFix.
2. The system displays the available maintenance requests.
3. The actor selects the resolved maintenance request.
4. The system displays the request details and current status.
5. The actor confirms that the problem has been resolved and provides the resolution information.
6. The system records the resolution information.
7. The system changes the request status to Closed.
8. The system records the closure information.
9. The system displays a closure confirmation.

**Alternative Flows:**

- **5a. Problem has not been resolved:** The actor indicates that the problem is still unresolved. The system does not close the request and retains its previous status.
- **5b. Resolution information is missing:** The system requests the missing information. The actor provides the required details and continues from Step 5.

**Postconditions:**
- If successful, the request is marked Closed and the resolution information is stored.
- If closure is refused, the request remains open or retains its previous status.

---

## Summary

The three use cases describe important activities in CampusFix: reporting a facility problem, reviewing a maintenance request, and closing a resolved request. They show how users interact with the system to support the maintenance request process.
