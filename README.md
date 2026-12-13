# Stena Line – Service Issue Management System

## About the Project

This project is a prototype of a service issue management system for Stena Line ferries and port terminals.

The purpose is to help staff report service-related problems, track their status, share information between shifts and identify recurring issues.

## Live Application

[Open the deployed application](https://benjaminkh55-prog.github.io/stena-line-service-log/)

## User Roles

The system is designed for the following user roles:

- **Onboard staff** – Reports service and comfort issues onboard ferries.
- **Port staff** – Reports issues in port terminals.
- **Shift manager** – Follows up on reported issues and coordinates shift handovers.
- **Route manager** – Reviews recurring problems and service information across routes.

**Prototype limitation:** These roles are currently documented as intended user groups. Separate user accounts, login functionality and role-based access control have not yet been implemented.

## Main Features

- Report service-related issues.
- Connect issues to specific departures and ferries.
- Set priority levels.
- Track issue statuses.
- Create passenger information messages.
- Write shift handover notes.
- View issue statistics.

## Test Accounts

The current prototype does not have a login system. Therefore, no functional test accounts or passwords are configured yet.

## How to Run Locally

The project is a static HTML prototype.

1. Clone the repository:

   `git clone https://github.com/benjaminkh55-prog/stena-line-service-log.git`

2. Open the project folder.

3. Open `prototype/index.html` in a web browser.

Alternatively, open a terminal in the `prototype` folder and run:

`python -m http.server 8000`

4. Open `http://localhost:8000` in your browser.

## Project Board

[View the GitHub Project](https://github.com/users/benjaminkh55-prog/projects/1)

## Documentation

- [01 – Understanding the Customer](docs/01-understanding-the-customer.md)
- [02 – Requirements](docs/02-requirements.md)
- [03 – User Stories](docs/03-user-stories.md)
- [04 – User Roles](docs/04-user-roles.md)
- [05 – Workflow](docs/05-workflow.md)
- [06 – Questions and Assumptions](docs/06-questions-and-assumptions.md)

## Project Scope

The system focuses on service and comfort-related issues. Safety reporting at sea is excluded.

## AI Log

See [AI-log.md](AI-log.md) for information about AI usage during the project.
