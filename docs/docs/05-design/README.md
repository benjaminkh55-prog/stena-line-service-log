# 05 – Design Sketches

## 1. Purpose

This document presents low-fidelity design sketches for the Stena Line Service Log.

The sketches describe the main screens and user flows for the four system roles:

- Onboard Staff
- Port Staff
- Shift Manager
- Route Manager

The purpose is to show how the interface supports the customer requirements. These are conceptual wireframes, not screenshots of a fully implemented production system.

## 2. Design Principles

The interface should:

- Be simple to use on an employee's work phone.
- Show only information within the user's authorised vessel or terminal.
- Make issue reporting quick and clear.
- Display issue status clearly.
- Support follow-up between departures.
- Restrict issue closure and passenger message publication to shift managers.
- Present recurring issue information to route managers.

## 3. View 1 – Login

**Users:** All roles.

**Purpose:** Identify the employee and load the correct role and access area.

```text
+----------------------------------+
|       STENA LINE SERVICE LOG     |
|                                  |
|  Employee login                  |
|                                  |
|  Email / Employee ID             |
|  [________________________]      |
|                                  |
|  Password                        |
|  [________________________]      |
|                                  |
|  [          LOG IN          ]    |
|                                  |
+----------------------------------+
```

After login, the system loads the employee's role and authorised vessel or terminal.

## 4. View 2 – Onboard Issue Reporting

**Users:** Onboard Staff.

**Purpose:** Allow an onboard employee to report a service problem on the assigned vessel.

```text
+----------------------------------+
| STENA LINE SERVICE LOG           |
| Role: Onboard Staff              |
| Vessel: Assigned vessel          |
|                                  |
| Report a problem                 |
|                                  |
| Category                         |
| [ Select category           v ]  |
|                                  |
| Location                         |
| [ Select location           v ]  |
|                                  |
| Description                      |
| [__________________________]     |
| [__________________________]     |
|                                  |
| [       SUBMIT ISSUE        ]    |
|                                  |
| My vessel's reported issues      |
|                                  |
| Issue #101        Open           |
| Issue #102        Resolved       |
+----------------------------------+
```

The employee can report and view issues belonging to the assigned vessel only.

## 5. View 3 – Terminal Issue Reporting

**Users:** Port Staff.

**Purpose:** Allow port employees to report and follow up on problems at their assigned terminal.

```text
+----------------------------------+
| STENA LINE SERVICE LOG           |
| Role: Port Staff                 |
| Terminal: Assigned terminal      |
|                                  |
| Report a terminal problem        |
|                                  |
| Category                         |
| [ Select category           v ]  |
|                                  |
| Location                         |
| [ Select location           v ]  |
|                                  |
| Description                      |
| [__________________________]     |
| [__________________________]     |
|                                  |
| [       SUBMIT ISSUE        ]    |
|                                  |
| Terminal issue list              |
|                                  |
| Issue #201        Open           |
| Issue #202        Resolved       |
+----------------------------------+
```

Terminal issues are handled separately and are not linked to vessel departures.

## 6. View 4 – Shift Manager Dashboard

**Users:** Shift Manager.

**Purpose:** Review issues, update their status and publish passenger messages.

```text
+----------------------------------+
| STENA LINE SERVICE LOG           |
| Role: Shift Manager              |
| Vessel: Authorised vessel        |
|                                  |
| Issue overview                   |
|                                  |
| Open:  8                         |
| Resolved: 12                     |
| Cannot be resolved onboard: 2    |
|                                  |
| Issue #101                       |
| Category: Cleaning               |
| Location: Cabin area             |
| Status: Open                     |
|                                  |
| [ UPDATE STATUS ]                |
| [ VIEW HISTORY ]                 |
|                                  |
| Passenger information            |
| [__________________________]     |
|                                  |
| Character limit: 200             |
| [       PUBLISH MESSAGE     ]    |
+----------------------------------+
```

Only the shift manager can close or finalise issues and publish passenger messages.

Passenger messages must not exceed 200 characters.

## 7. View 5 – Route Manager Dashboard

**Users:** Route Manager.

**Purpose:** Display recurring service problems for each vessel.

```text
+----------------------------------+
| STENA LINE SERVICE LOG           |
| Role: Route Manager              |
|                                  |
| Recurring problems               |
|                                  |
| Select vessel                    |
| [ Select vessel             v ]  |
|                                  |
| Top 5 recurring problems         |
|                                  |
| 1. Cleaning – Cabin area         |
| 2. Wi-Fi – Passenger deck        |
| 3. Cabin – Cabin area            |
| 4. Signage – Main corridor       |
| 5. Restaurant – Restaurant       |
|                                  |
| Matching rule:                   |
| Same category and location       |
| within 30 days                   |
+----------------------------------+
```

The route manager can view recurring issue statistics but cannot close issues or publish passenger messages.

## 8. User Flow – Onboard Staff

1. Employee opens the application.
2. Employee logs in with an individual account.
3. The system identifies the assigned vessel.
4. Employee opens the issue reporting view.
5. Employee selects a category and location.
6. Employee enters a description.
7. Employee submits the issue.
8. The issue is saved with Open status.
9. Employee can view issues belonging to the assigned vessel.

## 9. User Flow – Port Staff

1. Employee opens the application.
2. Employee logs in with an individual account.
3. The system identifies the assigned terminal.
4. Employee opens terminal issue reporting.
5. Employee selects a category and location.
6. Employee enters a description.
7. Employee submits the issue.
8. The issue is saved as a terminal issue.
9. Employee can view issues belonging to the assigned terminal.

Terminal issues are not connected to a vessel departure.

## 10. User Flow – Shift Manager

1. Shift manager logs in.
2. The system loads the authorised vessel.
3. Shift manager reviews reported issues.
4. Shift manager opens an issue and reviews its history.
5. Shift manager updates the issue status when appropriate.
6. If an issue cannot be resolved onboard, it remains available for follow-up.
7. Shift manager may publish a passenger message of maximum 200 characters.
8. The system records the responsible employee account.

## 11. User Flow – Route Manager

1. Route manager logs in.
2. The system loads the route manager's authorised overview.
3. Route manager selects a vessel.
4. The system displays recurring problems for that vessel.
5. The system matches issues using the same category and location within 30 days.
6. The system displays the five most frequent recurring problems.
7. Route manager uses the overview to identify areas requiring attention.

The route manager has read access to recurring statistics and cannot close issues or publish passenger messages.

## 12. Design Limitations

These sketches describe the intended user experience and role separation.

They do not demonstrate production-level authentication, backend authorisation or permanent data storage.

The actual implementation must enforce access permissions on the backend and must be tested against the customer requirements.
