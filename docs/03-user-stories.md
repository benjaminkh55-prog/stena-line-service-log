# 03 – User Stories

This document describes the functional user stories and misuse cases for the Stena Line Service Issue Management System. The stories are based on the customer decisions and agreed project scope.

## 1. MoSCoW Priorities

- **Must:** Essential for the system to meet the customer's requirements.
- **Should:** Important, but the system can operate without it initially.
- **Could:** Useful improvement if time and resources allow.
- **Won't:** Not included in the current scope.

---

## 2. Functional User Stories

### US-01 – Individual Employee Login

**As an** employee,  
**I want** to log in using my own account on my work phone,  
**so that** my access and actions are associated with me.

**Acceptance criteria:**
- Given that I have a valid employee account, when I enter my login details, then I can access the system.
- Given that I enter invalid login details, when I try to log in, then access is denied.
- Given that I am logged in, when I use the system, then my actions are associated with my account.

**Priority:** Must

### US-02 – Role-Based Access

**As an** employee,  
**I want** to see only the information and functions relevant to my role,  
**so that** information is restricted to authorised users.

**Acceptance criteria:**
- Given that I am onboard staff, when I log in, then I can access information about my assigned vessel.
- Given that I am port staff, when I log in, then I can access information about my assigned terminal.
- Given that I am a shift manager, when I log in, then I can access the management functions for my area of responsibility.
- Given that I am a route manager, when I log in, then I can access the relevant statistics and reports.

**Priority:** Must

### US-03 – Report an Onboard Service Issue

**As an** onboard employee,  
**I want** to report a service issue on my vessel,  
**so that** the problem can be followed up and resolved.

**Acceptance criteria:**
- Given that I am logged in as onboard staff, when I create a report, then I can enter a title, description, category and location.
- Given that I submit an onboard issue, when it is saved, then it is connected to my vessel and the current departure.
- Given that I report an issue, when it is created, then its initial status is Open.

**Priority:** Must

### US-04 – Report a Terminal Issue Separately

**As a** port employee,  
**I want** to report a problem in my assigned terminal,  
**so that** terminal problems can be managed separately from vessel departures.

**Acceptance criteria:**
- Given that I am logged in as port staff, when I report a terminal problem, then it is connected to my assigned terminal.
- Given that I create a terminal report, when it is saved, then it is not connected to a vessel departure.
- Given that I am not authorised for another terminal, when I try to access its reports, then access is denied.

**Priority:** Must

### US-05 – Select an Issue Category

**As an** employee,  
**I want** to select a category when reporting an issue,  
**so that** problems can be organised and analysed consistently.

**Acceptance criteria:**
- Given that I create an issue, when I select a category, then I can choose from the following six categories:
  - Cabin
  - Restaurant/Shop
  - Cleaning
  - Signage/Wayfinding
  - Technology/Wi-Fi
  - Other
- Given that I submit an issue, when it is saved, then exactly one category is associated with it.

**Priority:** Must

### US-06 – View Relevant Issues

**As an** employee,  
**I want** to view issues relevant to my vessel or terminal,  
**so that** I can understand which problems need attention.

**Acceptance criteria:**
- Given that I am onboard staff, when I view issues, then I see issues belonging to my vessel.
- Given that I am port staff, when I view issues, then I see issues belonging to my terminal.
- Given that I am a shift manager, when I view issues, then I can see the issues within my responsibility.
- Given that I do not have permission to access an issue, when I try to open it, then access is denied.

**Priority:** Must

### US-07 – Update Issue Information

**As an** employee,  
**I want** to add relevant information to an existing issue,  
**so that** other employees and shift managers can follow its progress.

**Acceptance criteria:**
- Given that I have access to an issue, when I add an update, then the update is associated with that issue.
- Given that I add an update, when it is saved, then the update is associated with my employee account.
- Given that I am not authorised to close an issue, when I try to close it, then the system denies the action.

**Priority:** Must

### US-08 – Manage Issue Statuses

**As a** shift manager,  
**I want** to manage the status of reported issues,  
**so that** employees can see the current situation.

**Acceptance criteria:**
- Given that I am a shift manager, when I manage an issue, then I can select one of these three statuses:
  - Open
  - Resolved
  - Cannot be resolved onboard
- Given that I am an employee without shift manager permissions, when I try to close an issue, then the action is denied.
- Given that an issue is marked as resolved or cannot be resolved onboard, when the status is saved, then the change is recorded.

**Priority:** Must

### US-09 – Carry Open Issues to the Next Departure

**As a** shift manager,  
**I want** open issues to remain available for the next departure,  
**so that** unresolved problems are not lost during shift handover.

**Acceptance criteria:**
- Given that an issue is still open at the end of a departure, when the next departure begins, then the issue remains available for follow-up.
- Given that an issue is carried forward, when employees view it, then its previous information and history remain available.
- Given that an issue has been resolved, when the next departure begins, then it is not treated as an open issue.

**Priority:** Must

### US-10 – Identify Recurring Issues

**As a** shift manager,  
**I want** the system to identify recurring issues,  
**so that** repeated problems can be recognised and investigated.

**Acceptance criteria:**
- Given that two or more issues have the same category and location, when they occur within a 30-day period, then the system identifies them as recurring.
- Given that the category or location differs, when the system compares issues, then they are not treated as a match under this rule.
- Given that matching issues are identified, when they are displayed, then the relevant issue records remain accessible.

**Priority:** Must

### US-11 – View Recurring Issue Statistics

**As a** route manager,  
**I want** to see the five most frequent recurring problems for each vessel,  
**so that** I can identify where service improvements are needed.

**Acceptance criteria:**
- Given that I am a route manager, when I open the statistics view, then I can see recurring issues grouped by vessel.
- Given that recurring issues exist, when the results are displayed, then the five most frequent problems for each vessel are shown.
- Given that fewer than five recurring problems exist for a vessel, when the results are displayed, then all matching problems are shown.

**Priority:** Must

### US-12 – Create Passenger Information Messages

**As a** shift manager,  
**I want** to create and publish passenger information messages,  
**so that** passengers can receive relevant service updates.

**Acceptance criteria:**
- Given that I am a shift manager, when I create a passenger message, then I can enter the message text.
- Given that I enter more than 200 characters, when I try to publish the message, then publication is prevented.
- Given that I am not a shift manager, when I try to publish a passenger message, then the action is denied.
- Given that a message is published, when it is displayed, then it contains no more than 200 characters.

**Priority:** Must

### US-13 – Retain Issue History

**As a** manager,  
**I want** issue history to be retained for at least one year,  
**so that** previous problems and decisions can be reviewed.

**Acceptance criteria:**
- Given that an issue has been created, when its information is updated, then its relevant history is retained.
- Given that I have permission to view an issue, when I open its history, then I can review the available recorded information.
- Given that an issue is older than a few months, when it is still within the one-year retention period, then its history remains available.

**Priority:** Must

### US-14 – Keep Safety Reporting Outside the System

**As a** Stena Line customer,  
**I want** safety reporting to remain outside this system,  
**so that** the service issue system is not used as a replacement for safety procedures.

**Acceptance criteria:**
- Given that an employee uses the system, when they report a service issue, then the system is intended for service-related problems only.
- Given that a safety incident occurs, when it needs to be reported, then the employee must use the separate safety reporting process.
- Given that the system is used, when its scope is described, then safety reporting is clearly stated as out of scope.

**Priority:** Must

---

## 3. Misuse Cases

The following misuse cases describe actions that unauthorised users might attempt. The system should prevent these actions through access control and validation.

### MU-01 – Unauthorised Access to Another Vessel or Terminal

**As an** unauthorised user,  
**I want** to view reports belonging to another vessel or terminal,  
**so that** I can access information outside my responsibility.

**Expected system response:**
- The system denies access to information outside the user's assigned vessel or terminal.
- Users cannot bypass access restrictions by changing a URL or issue identifier.
- Access restrictions must be enforced by the system, not only by hiding interface elements.

**Priority:** Must

### MU-02 – Unauthorised Issue Closure

**As an** employee without shift manager permissions,  
**I want** to close an issue,  
**so that** I can change its status without approval.

**Expected system response:**
- Only authorised shift managers can close or finalise issues.
- The system rejects unauthorised status changes.
- The system records authorised status changes.

**Priority:** Must

### MU-03 – Unauthorised Passenger Message Publication

**As an** unauthorised employee,  
**I want** to publish a passenger information message,  
**so that** I can communicate directly with passengers without permission.

**Expected system response:**
- Only shift managers can publish passenger messages.
- The system rejects publication attempts from other roles.
- Messages exceeding 200 characters cannot be published.

**Priority:** Must

### MU-04 – Unauthorised Modification of Issue Data

**As an** unauthorised user,  
**I want** to change or manipulate issue information,  
**so that** I can interfere with the accuracy of reported problems.

**Expected system response:**
- The system validates user permissions before accepting changes.
- Users cannot modify information outside their authorised scope.
- User-submitted text is handled safely and displayed as text rather than executable HTML or script.
- Relevant changes are associated with the account that performed them.

**Priority:** Must

---

## 4. Scope and Customer Rules

The following rules apply across the user stories:

1. Each shift corresponds to one departure.
2. Each employee uses an individual account and work phone.
3. Onboard staff access information for their assigned vessel.
4. Port staff access information for their assigned terminal.
5. Terminal issues are managed separately and are not linked to departures.
6. Only shift managers can close issues and publish passenger messages.
7. The system uses exactly three issue statuses: Open, Resolved and Cannot be resolved onboard.
8. Recurring issues are matched by the same category and location within 30 days.
9. Route managers can view the five most frequent recurring issues per vessel.
10. Passenger messages must not exceed 200 characters.
11. Issue history must be retained for at least one year.
12. Safety reporting is outside the system's scope.

## 5. Notes on Implementation

These user stories describe the agreed requirements. They do not claim that every requirement is already implemented in the current prototype.

Authentication, access control, data persistence and history retention must be evaluated separately against the technical limitations of the prototype. In particular, client-side role restrictions alone are not sufficient security for a production system.
