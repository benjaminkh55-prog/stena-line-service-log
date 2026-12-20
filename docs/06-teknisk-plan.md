# 06 – Technical Plan

## 1. Purpose

This document describes the proposed technical structure of the Stena Line Service Log.

The purpose is to explain how the system should support the customer's requirements for issue reporting, access control, issue management, recurring issue identification and data retention.

This plan describes the intended solution. It does not claim that all components or functions are already implemented.

## 2. System Overview

The Stena Line Service Log is intended to be a web-based application that can be used by employees on their work phones.

The proposed system consists of the following main parts:

- **Frontend:** The user interface used to report, view and manage issues.
- **Backend:** The application logic that processes requests and enforces business rules.
- **Database:** Stores users, roles, issues, updates and issue history.
- **Authentication:** Identifies employees using individual accounts.
- **Authorisation:** Controls which data and actions each user can access.

The frontend must not be treated as the only security layer. Important permissions and business rules must also be enforced by the backend.

## 3. User Roles and Access Control

The system must support four user roles:

1. Onboard Staff
2. Port Staff
3. Shift Manager
4. Route Manager

Access must be restricted by both role and authorised area.

### Onboard Staff

- Can report onboard issues.
- Can view issues belonging to their assigned vessel.
- Can add permitted updates.
- Cannot close or finalise issues.

### Port Staff

- Can report terminal issues.
- Can view issues belonging to their assigned terminal.
- Can add permitted updates.
- Cannot access vessel departure issues outside their authorised permissions.

### Shift Manager

- Can review and manage issues within their authorised vessel.
- Is the only role permitted to close or finalise issues.
- Is the only role permitted to publish passenger information messages.

### Route Manager

- Can view recurring issue statistics for relevant vessels.
- Can view the five most frequently recurring problems per vessel.
- Cannot close or finalise issues.
- Cannot publish passenger messages.

### Permission Matrix

The following matrix defines the permissions for each user role.

| Action | Onboard Staff | Port Staff | Shift Manager | Route Manager |
|---|---|---|---|---|
| Report onboard issue | Yes | No | Yes | No |
| Report terminal issue | No | Yes | No | No |
| View onboard issues | Assigned vessel | No | Authorised vessel | Recurring statistics |
| View terminal issues | No | Assigned terminal | No | No |
| Add issue updates | Assigned vessel | Assigned terminal | Authorised vessel | No |
| Close or finalise issues | No | No | Yes | No |
| Publish passenger messages | No | No | Yes | No |
| View top five recurring problems per vessel | No | No | No | Yes |

### Access Control Rules

- Each employee must use an individual account.
- Onboard staff can only access information belonging to their assigned vessel.
- Port staff can only access information belonging to their assigned terminal.
- Shift managers can manage issues and publish passenger messages within their authorised vessel.
- Route managers can access recurring issue statistics but cannot close issues or publish passenger messages.
- Terminal issues must remain separate from vessel departures.
- Permissions must be checked by the backend, not only by the frontend.
- Each action must be associated with the employee account responsible for it.

## 4. Issue Data Structure

Each issue should contain the information needed to identify and follow up on the problem.

Proposed issue fields:

| Field | Description |
|---|---|
| Issue ID | Unique identifier for the issue. |
| Title | Short description of the problem. |
| Description | Detailed information about the problem. |
| Category | One of the six approved categories. |
| Location | The location where the problem occurred. |
| Status | Open, Resolved or Cannot Be Resolved Onboard. |
| Reporter ID | Employee account that reported the issue. |
| Created At | Date and time when the issue was reported. |
| Updated At | Date and time of the latest update. |
| Vessel ID | Vessel associated with an onboard issue. |
| Departure ID | Relevant departure for an onboard issue. |
| Terminal ID | Terminal associated with a terminal issue. |

An issue must be associated with the correct operational area:

- Onboard issues are connected to a vessel and departure.
- Terminal issues are connected to a terminal and are not connected to a vessel departure.

The data model must support this distinction and prevent incorrect associations.

## 5. Issue Categories and Statuses

The system must use exactly six issue categories:

1. Cabin
2. Restaurant / Shop
3. Cleaning
4. Signage / Finding Your Way
5. Technology / Wi-Fi
6. Other

The system must use exactly three issue statuses:

- Open
- Resolved
- Cannot Be Resolved Onboard

Only shift managers may close or finalise issues.

The system must record status changes in the issue history.

## 6. Issue History and Shift Handover

One shift corresponds to one departure.

When a departure ends, all onboard issues that remain Open must remain available for follow-up during the next departure.

The system must preserve:

- Original issue information.
- Previous updates.
- Status changes.
- The employee account responsible for each recorded update or change.

Terminal issues must be managed separately and must not be included in the vessel departure handover process.

Issue history must be retained for at least one year.

## 7. Recurring Issue Identification

The system must identify recurring problems using the customer's matching rule.

Two or more issues match when they have:

- The same category.
- The same location.
- Occurrences within a 30-day period.

All three conditions must be met.

The system should use this matching rule when calculating recurring issue statistics.

Route managers must be able to view the five most frequent recurring problems for each vessel.

## 8. Passenger Information

The system must support passenger information messages.

The following rules apply:

- Only shift managers may publish messages.
- A message may contain a maximum of 200 characters.
- The system must reject messages that exceed the character limit.
- Publication actions must be associated with the responsible employee account.

The intended passenger information channel must be confirmed as part of implementation planning if it is not already defined.

## 9. Security Requirements

Security must be enforced throughout the application.

Important measures include:

- Individual employee accounts.
- Secure authentication.
- Role-based authorisation.
- Access restrictions based on vessel or terminal.
- Backend validation of permissions.
- Validation of issue data and status changes.
- Recording of relevant actions in the issue history.
- Prevention of unauthorised issue closure.
- Prevention of unauthorised passenger message publication.

A user must not be able to gain additional permissions by changing frontend data or sending requests directly to the backend.

## 10. Suggested Technical Architecture

The final technology choices must be aligned with the existing repository and course requirements.

The proposed architecture contains:

### Frontend

- Responsive web interface.
- Forms for reporting and updating issues.
- Issue lists and issue details.
- Role-specific views.
- Statistics view for route managers.

### Backend

- Authentication and authorisation.
- Issue creation and update logic.
- Validation of categories, statuses and operational areas.
- Shift handover logic.
- Recurring issue matching.
- Passenger message validation and publication permissions.

### Database

- Employee accounts and roles.
- Vessels and departures.
- Terminals.
- Issues.
- Issue updates and history.
- Passenger information messages.

The backend must be the authoritative source for permissions and important business rules.

## 11. Validation and Testing

The system should be tested against the customer's requirements.

Important test cases include:

1. An onboard employee can report an issue for the authorised vessel.
2. A port employee can report an issue for the authorised terminal.
3. A terminal issue cannot be linked to a vessel departure.
4. Users cannot access issues outside their authorised area.
5. Only shift managers can close or finalise issues.
6. Only shift managers can publish passenger messages.
7. Passenger messages longer than 200 characters are rejected.
8. Open onboard issues remain available after a departure ends.
9. Recurring issues are matched by category, location and the 30-day rule.
10. Route managers can view the five most frequent recurring problems per vessel.
11. Issue history is retained for at least one year.

## 12. Success Metrics

The system should meet the following two measurable targets.

### Metric 1 – Open Issue Handover

**Target:** 100% of open onboard issues remain available for follow-up during the next departure.

### Metric 2 – Recurring Issue Identification

**Target:** 100% of issue pairs that meet the agreed category, location and 30-day matching rule are identified as recurring.

These metrics describe expected system performance and must be verified through testing.

## 13. Scope Limitations

The following areas are outside the system's scope:

- Safety reporting and safety incidents.
- Replacing the existing safety reporting process.
- Automatically granting users permissions outside their assigned area.

Safety incidents must continue to be handled through the separate safety reporting process.

## 14. Implementation Status

The technical architecture and requirements in this document describe the intended solution.

The current repository may contain a prototype with a more limited implementation.

Features must only be described as implemented when they have been verified in the actual application.

Any future development should be compared against this plan and the customer's confirmed requirements.
