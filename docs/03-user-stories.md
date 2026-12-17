# 03 – User Stories

## 1. Purpose

This document describes the functional requirements of the Stena Line Service Log from the perspective of its users.

Each user story includes acceptance criteria and a MoSCoW priority.

## 2. User Stories

### US-01 – Report an onboard issue

**As an** onboard staff member,  
**I want to** report a service-related issue,  
**So that** problems on my vessel can be documented and followed up.

**Acceptance criteria:**
- Given that I am logged in, when I report an issue, then I can enter a title and description.
- I must select one of the six issue categories.
- I must enter the issue location.
- The issue must be connected to my authorised vessel and current departure.
- The initial status must be Open.

**Priority:** Must have

### US-02 – Report a terminal issue

**As a** port staff member,  
**I want to** report an issue at my terminal,  
**So that** terminal-related problems can be followed up separately.

**Acceptance criteria:**
- Given that I am logged in, when I report a terminal issue, then I can enter its title, description, category and location.
- The issue must be connected to my authorised terminal.
- The issue must not be connected to a vessel departure.
- The initial status must be Open.

**Priority:** Must have

### US-03 – Select an issue category

**As an** employee,  
**I want to** select a category when reporting an issue,  
**So that** issues can be organised consistently.

**Acceptance criteria:**
- The system provides exactly six categories:
  - Cabin
  - Restaurant/Shop
  - Cleaning
  - Signage/Wayfinding
  - Technology/Wi-Fi
  - Other
- Every reported issue must have one category.

**Priority:** Must have

### US-04 – View issues within my authorised area

**As an** employee,  
**I want to** view issues belonging to my assigned vessel or terminal,  
**So that** I can follow up on relevant problems.

**Acceptance criteria:**
- Onboard staff can view issues belonging to their assigned vessel.
- Port staff can view issues belonging to their assigned terminal.
- Users cannot access issues outside their authorised area.

**Priority:** Must have

### US-05 – Add information to an issue

**As an** authorised employee,  
**I want to** add information to an existing issue,  
**So that** other authorised users can follow its progress.

**Acceptance criteria:**
- Authorised employees can add relevant updates.
- Each update must be associated with the employee's individual account.
- Updates must be retained in the issue history.

**Priority:** Must have

### US-06 – Preserve issue history

**As a** shift manager,  
**I want to** keep a history of reported issues and changes,  
**So that** previous information is not lost.

**Acceptance criteria:**
- Original issue information must be retained.
- Relevant updates and status changes must be recorded.
- The history must be retained for at least one year.

**Priority:** Must have

### US-07 – Carry open issues to the next departure

**As a** shift manager,  
**I want to** ensure that unresolved onboard issues remain available after a departure ends,  
**So that** problems are not forgotten between shifts.

**Acceptance criteria:**
- One shift corresponds to one departure.
- All issues with status Open must remain available for follow-up during the next departure.
- Previous issue information and history must be preserved.
- Resolved issues must not be treated as open problems.
- Terminal issues must be handled separately.

**Priority:** Must have

### US-08 – Manage issue statuses

**As a** shift manager,  
**I want to** manage issue statuses,  
**So that** the system accurately reflects the situation.

**Acceptance criteria:**
- The system uses exactly three statuses:
  - Open
  - Resolved
  - Cannot be resolved onboard
- Only shift managers may close or finalise issues.
- Status changes must be recorded in the issue history.

**Priority:** Must have

### US-09 – Identify recurring issues

**As a** route manager,  
**I want to** identify recurring problems,  
**So that** repeated service issues can be analysed.

**Acceptance criteria:**
- Issues are considered matching when they have the same category.
- They must also have the same location.
- They must occur within a 30-day period.
- Issues that do not meet all conditions must not be classified as matching recurring issues.

**Priority:** Must have

### US-10 – View recurring issue statistics

**As a** route manager,  
**I want to** view the five most frequent recurring problems for each vessel,  
**So that** I can identify areas that need improvement.

**Acceptance criteria:**
- Statistics must be organised by vessel.
- The five most frequent recurring problems must be displayed for each vessel.
- Statistics must use the agreed recurring issue matching rule.

**Priority:** Should have

### US-11 – Publish passenger information

**As a** shift manager,  
**I want to** publish passenger information messages,  
**So that** passengers can receive relevant service information.

**Acceptance criteria:**
- Only shift managers can publish messages.
- Messages must contain no more than 200 characters.
- Users without the required permission must be prevented from publishing.

**Priority:** Must have

### US-12 – Use an individual employee account

**As an** employee,  
**I want to** use my own account,  
**So that** actions can be associated with the correct person.

**Acceptance criteria:**
- Each employee must have an individual account.
- Employees must authenticate before using the system.
- Updates and relevant actions must be associated with the employee account.

**Priority:** Must have

### US-13 – Restrict access by role and area

**As a** system administrator,  
**I want to** restrict access according to user roles and authorised areas,  
**So that** users only access information they are permitted to see.

**Acceptance criteria:**
- Onboard staff access their assigned vessel.
- Port staff access their assigned terminal.
- Shift managers have the permissions required to manage issues in their authorised area.
- Route managers can access relevant recurring issue statistics.
- Unauthorised actions must be denied.

**Priority:** Must have

### US-14 – Keep safety reporting separate

**As a** Stena Line employee,  
**I want to** use the established safety reporting process for safety incidents,  
**So that** safety reporting remains outside the service log.

**Acceptance criteria:**
- The service log is used for service-related problems.
- Safety reporting and safety incidents are handled through the separate safety reporting process.
- The service log must not replace the safety reporting system.

**Priority:** Must have

## 3. Misuse Cases

### MU-01 – Unauthorised issue access

**Threat:** A user attempts to access issues belonging to another vessel or terminal.

**Expected system behaviour:**
- The system checks the user's authorised area.
- Access outside that area is denied.
- Issue information is not exposed to unauthorised users.

### MU-02 – Unauthorised issue closure

**Threat:** An employee without shift manager permissions attempts to close or finalise an issue.

**Expected system behaviour:**
- The system checks the user's role.
- The action is denied.
- Only a shift manager may close or finalise an issue.

### MU-03 – Unauthorised passenger message publication

**Threat:** A user without shift manager permissions attempts to publish a passenger message.

**Expected system behaviour:**
- The system checks the user's permissions.
- Publication is denied.
- Messages exceeding 200 characters are rejected.

### MU-04 – Incorrect issue association

**Threat:** A user attempts to connect a terminal issue to a vessel departure or access an issue outside their authorised area.

**Expected system behaviour:**
- Terminal issues are associated with a terminal, not a vessel departure.
- The system validates the user's authorised area.
- Incorrect or unauthorised associations are prevented.

## 4. Customer Decisions and Operational Rules

The following decisions have been confirmed by the customer:

1. The system uses six issue categories.
2. One shift corresponds to one departure.
3. Every employee has an individual work phone and account.
4. Onboard staff see their assigned vessel.
5. Port staff see their assigned terminal.
6. Only shift managers may close or finalise issues.
7. Only shift managers may publish passenger information messages.
8. The system uses three statuses: Open, Resolved and Cannot be resolved onboard.
9. Recurring issues are matched by the same category and location within 30 days.
10. Route managers see the five most frequent recurring problems per vessel.
11. Passenger information messages may contain a maximum of 200 characters.
12. Issue history must be retained for at least one year.
13. Terminal issues are handled separately and are not linked to departures.
14. Safety reporting is outside the scope of the service log.

## 5. Implementation Note

These user stories describe the agreed requirements and expected behaviour.

They do not claim that all described functions have already been implemented or tested in the current prototype.
