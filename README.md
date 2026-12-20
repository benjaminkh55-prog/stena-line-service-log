# Stena Line – Service Log

## 1. Project Overview

Stena Line Service Log is a course project that explores how service-related issues can be reported, managed and followed up within Stena Line's ferry operations and port terminals.

The project includes a front-end prototype and supporting documentation describing the customer's needs, system requirements, user roles, workflows and proposed technical solution.

The main objective is to improve communication between employees, support shift handovers and provide a better overview of recurring service problems.

**Important:** The current application is a demonstration prototype. It does not yet implement every requirement described in the project documentation.

## 2. Project Links

- **GitHub Repository:** https://github.com/benjaminkh55-prog/stena-line-service-log
- **Deployed Application:** https://benjaminkh55-prog.github.io/stena-line-service-log/
- **GitHub Project Board:** https://github.com/users/benjaminkh55-prog/projects/1

## 3. Customer and Business Context

Stena Line operates ferries and port terminals where employees need to report and follow up on everyday service problems.

The customer has identified six issue categories:

1. Cabin
2. Restaurant / Shop
3. Cleaning
4. Signage / Finding Your Way
5. Technology / Wi-Fi
6. Other

The system is intended to support four main user roles:

- **Onboard Staff:** Reports and follows up on issues belonging to an assigned vessel.
- **Port Staff:** Reports and follows up on issues belonging to an assigned terminal.
- **Shift Manager:** Manages issues and is the only role permitted to close issues and publish passenger messages.
- **Route Manager:** Reviews recurring issue statistics for relevant vessels.

One shift corresponds to one departure. Terminal issues are managed separately and are not linked to vessel departures.

Safety reporting is outside the scope of this system.

## 4. Current Prototype

The repository contains a front-end demonstration prototype.

The current prototype includes:

- Demo login with four user roles.
- Role-specific interface views.
- Reporting of service issues.
- Viewing existing issues.
- Issue status management through the prototype's manager interface.
- Dashboard with issue statistics.
- Passenger information message preview.
- Shift handover notes.
- Basic protection against HTML injection when displaying user-submitted issue text.

The prototype is intended to demonstrate the main user interactions and role-based interface.

It should not be considered a complete production system.

## 5. Demo Accounts

The following fictional accounts are available for testing the prototype.

| Role | Username | Password |
|---|---|---|
| Onboard Staff | onboard.demo | OnboardDemo123! |
| Port Staff | port.demo | PortDemo123! |
| Shift Manager | shift.demo | ShiftDemo123! |
| Route Manager | route.demo | RouteDemo123! |

These are demonstration credentials only. They are stored in client-side code and must never be reused as real passwords.

## 6. How to Run the Application Locally

No additional installation is required for the current front-end prototype.

1. Clone or download the repository.
2. Open the project folder.
3. Navigate to the `prototype` folder.
4. Open `index.html` in a web browser.
5. Log in using one of the demo accounts.

The deployed version is also available through the project link above.

## 7. Customer Requirements and Business Rules

The planned system is based on the following customer decisions:

- Every employee has an individual work phone and login.
- Onboard employees can access issues belonging to their assigned vessel.
- Port employees can access issues belonging to their assigned terminal.
- Only shift managers may close issues and publish passenger messages.
- The system uses three statuses:
  - Open
  - Resolved
  - Cannot Be Resolved Onboard
- Open onboard issues remain available for follow-up during the next departure.
- Recurring issues are identified using the same category and location within a 30-day period.
- Route managers can view the five most frequently recurring problems per vessel.
- Passenger messages may contain a maximum of 200 characters.
- Issue history must be retained for at least one year.
- Terminal issues are managed separately from vessel departures.
- Safety reporting is handled outside the system.

These rules describe the agreed requirements and intended system behaviour. They should not automatically be interpreted as features already implemented in the prototype.

## 8. Security and Technical Limitations

The current application is a front-end prototype and has important limitations.

- Demo accounts and passwords are stored in client-side JavaScript.
- Authentication is not connected to a secure backend.
- Role restrictions are implemented in the front-end interface.
- There is no backend database.
- Data is not permanently stored between sessions.
- The prototype is not suitable for real employee accounts or sensitive operational information.

A production version would require secure authentication, server-side authorisation, persistent data storage and backend validation of important business rules.

Only fictional test data should be used in the prototype.

## 9. Project Documentation

The following documents describe the project and its requirements.

| Document | Description |
|---|---|
| [Understanding the Customer](docs/01-understanding-the-customer.md) | Customer background, needs and business context. |
| [Requirements](docs/02-requirements.md) | Functional and non-functional requirements. |
| [User Stories](docs/03-user-stories.md) | User stories, acceptance criteria and priorities. |
| [Use Cases](docs/03-use-cases.md) | Main user interactions and system workflows. |
| [User Roles and Permissions](docs/04-user-roles.md) | Roles, permissions and access restrictions. |
| [Issue Workflow](docs/05-workflow.md) | Issue statuses, handover and recurring issues. |
| [Decisions and Assumptions](docs/06-questions-and-assumptions.md) | Confirmed customer decisions and unresolved questions. |
| [Technical Plan](docs/06-teknisk-plan.md) | Proposed architecture, data structure, security and testing. |
| [AI Usage Log](docs/AI-log.md) | Documentation of AI assistance used during the project. |

## 10. Testing the Prototype

The prototype can be explored using the four demo accounts.

Suggested test scenarios:

1. Log in as Onboard Staff and report a service issue.
2. Log in as Port Staff and report a terminal issue.
3. Log in as Shift Manager and review reported issues.
4. Use the manager interface to change an issue status.
5. Add a shift handover note.
6. Log in as Route Manager and review the dashboard.
7. Preview a passenger information message.
8. Enter HTML-like text in an issue title, such as `<img src=x onerror=alert(1)>`, and check that it is displayed as text rather than executed.

These scenarios are intended to explore the current prototype. They do not prove that all planned customer requirements have been implemented.

## 11. Future Development

Further development should focus on bringing the prototype closer to the agreed customer requirements.

Potential development areas include:

- Secure authentication and individual employee accounts.
- Backend-enforced role and area permissions.
- Persistent database storage.
- Separate handling of onboard and terminal issues.
- Issue history and departure handover.
- Recurring issue identification using category, location and the 30-day rule.
- Route manager statistics showing the five most frequent recurring problems per vessel.
- Passenger message publication with a 200-character limit.
- Automated validation and testing of customer requirements.

Implementation should be guided by the requirements and technical plan.

## 12. Project Status

**Project type:** Course project  
**Current stage:** Front-end prototype with supporting documentation  
**Target release:** v1.0

The project combines a working demonstration of selected user interactions with documentation describing the intended solution.

The difference between implemented prototype features and planned functionality must remain clear throughout development and presentation.
