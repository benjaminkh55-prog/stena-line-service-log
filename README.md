# Stena Line – Service Issue Management System

## Project
A prototype for reporting and managing service-related issues on Stena Line ferries and port terminals.

## Important Links
- **Live application:** https://benjaminkh55-prog.github.io/stena-line-service-log/
- **GitHub Project:** https://github.com/users/benjaminkh55-prog/projects/1
- **Repository:** https://github.com/benjaminkh55-prog/stena-line-service-log

## User Roles and Demo Accounts

| Role | Demo username | Demo password |
|---|---|---|
| Onboard staff | onboard.demo | OnboardDemo123! |
| Port staff | port.demo | PortDemo123! |
| Shift manager | shift.demo | ShiftDemo123! |
| Route manager | route.demo | RouteDemo123! |

**Important:** These are illustrative demo identities only. The prototype does not currently have login functionality, user accounts or role-based access control. The credentials cannot be used to sign in.

## Main Features
- Report service issues with title, location, departure, priority and description.
- View existing issues and update the status of sample issues.
- Preview passenger information messages.
- Write shift handover notes.
- View issue statistics.

## Prototype Limitations
This is a static front-end prototype. Data is not stored permanently and is lost when the page is reloaded. Passenger messages are previews, and handover notes are not saved to a database. Authentication, authorisation and role-based permissions have not been implemented.

## Run Locally
1. Clone the repository:
   `git clone https://github.com/benjaminkh55-prog/stena-line-service-log.git`
2. Open the project folder.
3. Open `prototype/index.html` in a browser.

Alternatively, run `python -m http.server 8000` inside the `prototype` folder and visit `http://localhost:8000`.

## Documentation
- [Understanding the Customer](docs/01-understanding-the-customer.md)
- [Requirements](docs/02-requirements.md)
- [User Stories](docs/03-user-stories.md)
- [User Roles](docs/04-user-roles.md)
- [Workflow](docs/05-workflow.md)
- [Questions and Assumptions](docs/06-questions-and-assumptions.md)
- [AI Log](AI-log.md)

## Project Scope
The prototype focuses on service and comfort-related issues. Safety reporting at sea is excluded.

## Demo Video
The demonstration video will be added here after recording.
