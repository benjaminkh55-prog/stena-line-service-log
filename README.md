
# Stena Line – Service Issue Management System

## Project Overview

This project is a prototype of a Service Issue Management System for Stena Line.

The purpose of the system is to help employees report, manage and follow up on service issues that occur on ferries and in port terminals.

The system provides different user roles with different responsibilities. It helps improve communication between onboard staff, port staff and managers.

## Project Links

- **GitHub Repository:** https://github.com/benjaminkh55-prog/stena-line-service-log
- **Deployed Application:** https://benjaminkh55-prog.github.io/stena-line-service-log/
- **GitHub Project Board:** https://github.com/users/benjaminkh55-prog/projects/1

## How to Run the Application Locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `prototype/index.html` in a web browser.
4. Log in using one of the demo accounts listed below.

No additional installation is required for this front-end prototype.

## Demo Accounts and User Roles

Use the following test accounts to log in to the application.

| Role | Username | Password |
|---|---|---|
| Onboard Staff | onboard.demo | OnboardDemo123! |
| Port Staff | port.demo | PortDemo123! |
| Shift Manager | shift.demo | ShiftDemo123! |
| Route Manager | route.demo | RouteDemo123! |

### Role Permissions

**1. Onboard Staff**
- Report service issues onboard ferries.
- Enter an issue title, location, ferry, priority and description.

**2. Port Staff**
- Report service issues related to port terminals.
- Provide information about the location and issue.

**3. Shift Manager**
- View reported issues.
- Change the status of issues.
- Write and save shift handover notes.

**4. Route Manager**
- View the dashboard and issue statistics.
- Review service information.
- Preview passenger information messages.

## Main Features

- Demo login with four different user roles.
- Role-based interface and permissions in the prototype.
- Report new service issues.
- View existing service issues.
- Change issue statuses as a manager.
- Dashboard with issue statistics.
- Passenger information message preview.
- Shift handover notes.
- Basic protection against HTML injection when displaying user-submitted issue text.

## Security and Prototype Limitations

This project is a front-end demonstration prototype.

The demo accounts and passwords are stored in client-side JavaScript. This means they are visible in the source code and are not suitable for real-world authentication.

Role restrictions are implemented in the front-end interface and are not enforced by a secure backend.

The prototype does not use a backend database, so data is not permanently stored between sessions.

Only fictional test data should be used. Never enter real passwords or sensitive personal information.

## Project Documentation

The following documents describe the project and its development:

- [Understanding the Customer](docs/01-understanding-the-customer.md)
- [Requirements](docs/02-requirements.md)
- [User Stories](docs/03-user-stories.md)
- [User Roles](docs/04-user-roles.md)
- [Workflow](docs/05-workflow.md)
- [Questions and Assumptions](docs/06-questions-and-assumptions.md)
- [AI Usage Log](AI-log.md)

## Testing

The application can be tested using the four demo accounts above.

Suggested test scenarios:

1. Log in as Onboard Staff and report a new service issue.
2. Log in as Port Staff and report a terminal issue.
3. Log in as Shift Manager and change an issue status.
4. Log in as Shift Manager and add a handover note.
5. Log in as Route Manager and view the dashboard and preview passenger information.
6. Try entering HTML-like text in an issue title, for example `<img src=x onerror=alert(1)>`, and check that it is displayed as text rather than executed.

## Version

**Target release:** v1.0

This release represents the completed course prototype and its documented features and limitations.
