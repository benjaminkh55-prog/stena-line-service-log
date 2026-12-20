# 01 – Understanding the Customer

## 1. Customer Overview

Stena Line is a ferry operator providing passenger and freight transport between different ports. Its operations involve employees working onboard vessels and at port terminals.

This project focuses on improving how employees report, manage and follow up service-related problems that affect passenger comfort and the customer experience.

The proposed Stena Line Service Log is an internal tool for employees. It is not intended for safety reporting or emergency management.

## 2. Current Situation and Problem

Service-related problems may occur onboard vessels or in port terminals. Examples include cabin issues, cleaning problems, restaurant or shop issues, unclear signage and technical problems such as Wi-Fi.

Without a shared reporting process, information about problems may be difficult to communicate between employees and shifts. Problems may also be reported more than once or remain unresolved without clear follow-up.

The project addresses these challenges by proposing a central service log where employees can report issues and authorised managers can follow their status.

## 3. Customer Goals

The main customer goals are to:

- Make service-related problems easier to report.
- Improve communication between employees and shift managers.
- Ensure that unresolved onboard issues can be followed up on the next departure.
- Identify recurring problems by category and location within 30 days.
- Give route managers an overview of the five most frequently recurring problems per vessel.
- Provide clear passenger information when appropriate.
- Restrict access to the correct vessel or terminal.

## 4. Users and Their Needs

### Onboard Staff

Onboard staff need to report service-related problems on their assigned vessel. They need to select a category and location and describe the problem.

They should only see issues belonging to their assigned vessel.

### Port Staff

Port staff need to report service-related problems at their assigned terminal.

Terminal issues are handled separately and are not connected to a vessel departure.

### Shift Manager

The shift manager needs to review and follow up issues for the relevant vessel and departure.

Only the shift manager may close issues and publish passenger messages.

### Route Manager

The route manager needs an overview of recurring service problems across vessels and access to the five most frequently recurring problems per vessel.

The route manager does not automatically receive permission to close issues or publish passenger messages.

## 5. Personas

The following personas are fictional examples created to represent the system's intended users. They are not real Stena Line employees and are not based on interviews.

### Persona 1 – Alex, Onboard Employee

- **Role:** Onboard Staff
- **Work environment:** Passenger ferry
- **Main goal:** Report service problems quickly during a busy shift.
- **Needs:** A simple reporting form, clear categories and the ability to identify the correct location.
- **Access requirement:** Alex should only see issues belonging to the assigned vessel.
- **Frustration:** Problems can be difficult to follow up when information is passed between different employees and departures.

### Persona 2 – Sam, Shift Manager

- **Role:** Shift Manager
- **Work environment:** Passenger ferry
- **Main goal:** Keep track of service problems and ensure that unresolved issues are followed up.
- **Needs:** An overview of reported issues, status management, issue history and the ability to publish short passenger messages.
- **Access requirement:** Sam manages issues within the authorised vessel scope.
- **Frustration:** Incomplete information and recurring problems make it harder to coordinate service improvements.

## 6. Operational Context

The system must reflect the customer's working arrangements:

- Each employee has an individual work phone and login.
- Onboard employees see information for their assigned vessel.
- Port employees see information for their assigned terminal.
- One shift corresponds to one departure.
- Unresolved onboard issues can be carried forward to the next departure.
- Terminal issues are managed separately from vessel departures.
- Only the shift manager may close issues and publish passenger messages.
- The system is limited to service and passenger comfort matters.

## 7. Issue Categories and Statuses

The customer has defined six issue categories:

1. Cabin
2. Restaurant / Shop
3. Cleaning
4. Signage / Finding Your Way
5. Technology / Wi-Fi
6. Other

The system uses three statuses:

- Open
- Resolved
- Cannot Be Resolved Onboard

A recurring issue is identified when the same category and location occur within a 30-day period.

The route manager should be able to view the five most frequently recurring problems per vessel.

Passenger messages must not exceed 200 characters.

## 8. Scope and Limitations

The project covers:

- Reporting service-related problems onboard and at terminals.
- Role-based access to vessel and terminal information.
- Issue status management by authorised shift managers.
- Follow-up between onboard departures.
- Identification of recurring problems.
- Overview information for route managers.
- Short passenger messages published by shift managers.

The following are outside the project scope:

- Safety incidents and emergency reporting.
- Medical incidents.
- Security reporting.
- A complete operational or maintenance management system.

The prototype is a front-end demonstration. It does not provide production-level authentication, a backend or permanent data storage.

## 9. Expected Benefits

The proposed system is expected to:

- Improve the visibility of service-related problems.
- Reduce the risk of issues being lost between departures.
- Make recurring problems easier to identify.
- Improve communication between employees and managers.
- Support more consistent passenger information.
- Keep information within the correct operational access area.

These are expected benefits and must be evaluated through testing before they can be claimed as achieved results.

## 10. Sources and Evidence

The project requirements are based on the customer decisions and case information supplied for the Stena Line course assignment.

The following sources were used:

- **Course assignment:** Stena Line Service Log project description and submission requirements.
- **Customer information:** Stena Line customer discussion/thread provided through Learnpoint. This is the source for the confirmed operational decisions used in the project.
- **Project documentation:** Requirements, user stories, use cases, user roles, workflow and customer decisions documented in this repository.

No direct employee interviews or independent field observations were conducted for this project.

The personas in this document are fictional design personas, not verified descriptions of actual employees.

## 11. Summary

Stena Line Service Log is designed to support the reporting and follow-up of service and comfort issues onboard vessels and at port terminals.

The project is based on four user roles with different access rights. It follows the customer's decisions about categories, statuses, departures, recurring problems and passenger messages.

The system does not include safety reporting. Its purpose is to improve service-related communication, follow-up and visibility.
