# 06 – Customer Decisions and Assumptions

## 1. Purpose

This document records the customer decisions that guide the development of Stena Line Service Log.

It also identifies assumptions and details that have not yet been fully specified. Confirmed customer decisions must be treated as requirements. Unconfirmed details must not be presented as agreed functionality.

## 2. Confirmed Customer Decisions

The following decisions have been established by the customer.

### Users and Access

- Each employee has an individual work phone and login.
- Onboard staff can access issues belonging to their assigned vessel.
- Port staff can access issues belonging to their assigned terminal.
- Terminal issues are managed separately and are not linked to a vessel departure.
- Only the shift manager may close issues and publish passenger messages.

### Work Organisation

- One shift corresponds to one departure.
- Open onboard issues can be carried forward to the next departure.
- The system must retain issue history for at least one year.

### Issue Categories

The system uses six categories:

1. Cabin
2. Restaurant / Shop
3. Cleaning
4. Signage / Finding Your Way
5. Technology / Wi-Fi
6. Other

### Issue Statuses

The system uses three statuses:

- Open
- Resolved
- Cannot Be Resolved Onboard

### Recurring Issues and Reporting

- A recurring issue is identified by the same category and location within a 30-day period.
- The route manager can view the five most frequently recurring problems per vessel.

### Passenger Information

- Passenger messages may contain a maximum of 200 characters.
- Only the shift manager may publish passenger messages.

### Scope and Safety

- The system handles service and passenger-comfort issues.
- Safety reporting is completely outside the system and must use separate procedures.

## 3. Assumptions Used in the Project

The following points are working assumptions or design choices where the customer has not provided a complete specification.

- The system should use role-based access control to restrict information and actions.
- Vessel and terminal information should be separated so that users only access their authorised operational area.
- Each issue should have enough information to identify its category, location and current status.
- Issue history should make it possible to understand what happened to an issue over time.
- The system should support use on employees' work phones.
- The interface should be simple and suitable for use during daily operations.

These assumptions should be reviewed if the customer provides more detailed requirements.

## 4. Points That Still Need Clarification

The following details are not fully established by the available customer decisions:

1. Which exact information fields must be required when an employee reports an issue?
2. Are priority levels needed, or should all issues use the same priority?
3. Who may edit an issue or change its status before it is closed?
4. What should happen when an issue cannot be resolved onboard?
5. What is the detailed retention and deletion procedure after the minimum one-year history period?
6. Are there additional authentication or security requirements beyond individual employee logins and role-based access?

These points should not be treated as confirmed customer requirements until they have been discussed and agreed.

## 5. Important Distinction: Confirmed Decisions and Assumptions

The project must distinguish between:

- **Confirmed decisions:** Requirements explicitly established by the customer.
- **Assumptions:** Practical design choices used where details are missing.
- **Open questions:** Matters that still require clarification.

This distinction helps prevent the development team from introducing functionality that the customer has not requested or approved.

## 6. Scope Limitations

Stena Line Service Log is intended for service-related problems onboard vessels and at port terminals.

It is not a safety reporting system, an emergency management system or a replacement for the organisation's established safety procedures.

The project should remain within the agreed customer scope unless new requirements are formally discussed and accepted.

## 7. Summary

The customer has established the main user roles, access boundaries, issue categories, statuses, shift structure, recurring issue rules, passenger message limit and safety-related scope exclusion.

The remaining open questions concern implementation details that have not yet been fully specified.

This document provides a reference for keeping customer decisions, project assumptions and unresolved questions separate throughout development.
