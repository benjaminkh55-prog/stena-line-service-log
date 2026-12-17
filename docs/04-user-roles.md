# 04 – User Roles and Permissions

## 1. Purpose

This document describes the four user roles in the Stena Line Service Log and the permissions associated with each role.

Users must only access information and functions that are relevant to their role and assigned area of responsibility.

## 2. User Roles

### 2.1 Onboard Staff

Onboard staff work on vessels.

**Permissions:**
- Log in using an individual employee account.
- View issues belonging to their assigned vessel.
- Report new onboard service issues.
- Add relevant information and updates to issues they are authorised to access.
- View issue information and previous history within their authorised area.

**Restrictions:**
- Cannot access issues belonging to other vessels without permission.
- Cannot close or finalise issues.
- Cannot publish passenger information messages.

### 2.2 Port Staff

Port staff work in port terminals.

**Permissions:**
- Log in using an individual employee account.
- View issues belonging to their assigned terminal.
- Report new terminal service issues.
- Add relevant information and updates to issues they are authorised to access.
- View issue information and previous history within their authorised area.

**Restrictions:**
- Cannot access issues belonging to other terminals without permission.
- Terminal issues must be managed separately and must not be linked to vessel departures.
- Cannot close or finalise issues.
- Cannot publish passenger information messages.

### 2.3 Shift Manager

Shift managers are responsible for following up on service issues within their assigned area.

**Permissions:**
- Log in using an individual employee account.
- View issues within their area of responsibility.
- Review reported issues.
- Manage issue statuses using the three agreed statuses:
  - Open
  - Resolved
  - Cannot be resolved onboard
- Close or finalise issues.
- Create and publish passenger information messages of no more than 200 characters.

**Restrictions:**
- Cannot access information outside their authorised area.
- Must use the agreed issue categories and status values.

### 2.4 Route Manager

Route managers are responsible for monitoring recurring service problems across vessels.

**Permissions:**
- Log in using an individual employee account.
- View relevant statistics and reports across vessels.
- View the five most frequent recurring problems for each vessel.
- Review recurring problems identified using the agreed matching rule: the same category and location within 30 days.

**Restrictions:**
- Access to issue information must follow the assigned management permissions.
- Cannot close or finalise issues unless separately authorised as a shift manager.
- Cannot publish passenger information messages unless separately authorised as a shift manager.

## 3. Permission Matrix

| Function | Onboard Staff | Port Staff | Shift Manager | Route Manager |
|---|---|---|---|---|
| Individual login | Yes | Yes | Yes | Yes |
| View assigned vessel issues | Yes | No | Within assigned scope | Relevant statistics |
| View assigned terminal issues | No | Yes | Within assigned scope | Not specified |
| Report onboard issues | Yes | No | Within assigned scope | Not specified |
| Report terminal issues | No | Yes | Within assigned scope | Not specified |
| Add issue updates | Yes | Yes | Yes | Not specified |
| Manage issue status | No | No | Yes | No |
| Close or finalise issues | No | No | Yes | No |
| Publish passenger messages | No | No | Yes | No |
| View recurring issue statistics | No | No | Within assigned scope | Yes |

*Note: "Within assigned scope" means only the vessels or terminals for which the shift manager is authorised.*

## 4. General Access Control Rules

1. Every employee must use an individual account.
2. Onboard staff must only access their assigned vessel.
3. Port staff must only access their assigned terminal.
4. Terminal issues must remain separate from vessel departures.
5. Only shift managers may close or finalise issues.
6. Only shift managers may publish passenger information messages.
7. Passenger messages must not exceed 200 characters.
8. Access restrictions must be enforced by the system, not only by hiding interface elements.
9. Relevant actions and updates must be associated with the employee account that performed them.

## 5. Security Considerations

The system must prevent users from accessing or modifying information outside their permissions.

For example:
- A port employee must not be able to access another terminal's reports.
- An onboard employee must not be able to access another vessel's reports.
- An employee without shift manager permissions must not be able to close an issue.
- An employee without shift manager permissions must not be able to publish a passenger message.

These restrictions must be enforced by the system.

## 6. Scope Limitations

Safety reporting is outside the scope of the Stena Line Service Log. Employees must continue to use the separate safety reporting process.
