# 03 – Use Cases

## 1. Purpose

This document describes the main interactions between users and the Stena Line Service Log.

It defines the actors, preconditions, main flows and alternative flows for the system's key use cases.

These use cases are based on the customer's confirmed requirements and describe the intended system behaviour, not necessarily features already implemented in the prototype.

## 2. Actors

| Actor | Description |
|---|---|
| Onboard Staff | Reports and follows up on service issues on an assigned vessel. |
| Port Staff | Reports and follows up on service issues at an assigned terminal. |
| Shift Manager | Reviews and manages issues, closes or finalises issues, and publishes passenger information messages. |
| Route Manager | Reviews recurring issue statistics for vessels on the route. |

## 3. Use Case UC-01 – Report an Onboard Issue

**Primary actor:** Onboard Staff

**Goal:** Report a service-related problem on a vessel.

**Preconditions:**
- The employee is logged in.
- The employee has access to the relevant vessel.

**Main flow:**
1. The employee opens the issue reporting function.
2. The employee enters a title and description.
3. The employee selects one of the six issue categories.
4. The employee enters the issue location.
5. The system connects the issue to the employee's authorised vessel and current departure.
6. The system records the issue with the status Open.
7. The issue becomes available to authorised users.

**Alternative flows:**
- If required information is missing, the system asks the employee to complete it.
- If the employee does not have access to the vessel, the system prevents the report from being submitted.

**Postcondition:** The onboard issue is registered and available for follow-up.

## 4. Use Case UC-02 – Report a Terminal Issue

**Primary actor:** Port Staff

**Goal:** Report a service-related problem at a terminal.

**Preconditions:**
- The employee is logged in.
- The employee has access to the relevant terminal.

**Main flow:**
1. The employee opens the issue reporting function.
2. The employee enters a title and description.
3. The employee selects one of the six issue categories.
4. The employee enters the issue location.
5. The system connects the issue to the employee's authorised terminal.
6. The system records the issue with the status Open.
7. The issue becomes available to authorised users within the terminal's access area.

**Alternative flows:**
- If required information is missing, the system asks the employee to complete it.
- If the employee does not have access to the terminal, the system prevents the report from being submitted.

**Postcondition:** The terminal issue is registered without being linked to a vessel departure.

## 5. Use Case UC-03 – View Issues

**Primary actor:** Onboard Staff, Port Staff or Shift Manager

**Goal:** View issues within the user's authorised area.

**Preconditions:**
- The user is logged in.

**Main flow:**
1. The user opens the issue list.
2. The system identifies the user's role and authorised area.
3. The system displays the issues the user is permitted to access.
4. The user opens an issue to view its details and history.

**Alternative flows:**
- If no issues are available, the system displays an empty list.
- If the user attempts to access an issue outside their authorised area, access is denied.

**Postcondition:** The user has viewed the permitted issue information.

## 6. Use Case UC-04 – Add an Issue Update

**Primary actor:** An authorised employee

**Goal:** Add information about an existing issue.

**Preconditions:**
- The user is logged in.
- The user has permission to access the issue.

**Main flow:**
1. The user opens an issue.
2. The user enters an update or additional information.
3. The system saves the update.
4. The system records which employee added the update.
5. The update becomes part of the issue history.

**Alternative flows:**
- If the user does not have access, the system prevents the update.
- If the update is empty or invalid, the system asks the user to correct it.

**Postcondition:** The issue history contains the new update and its author.

## 7. Use Case UC-05 – Manage Issue Status

**Primary actor:** Shift Manager

**Goal:** Change an issue's status and close or finalise it when appropriate.

**Preconditions:**
- The shift manager is logged in.
- The shift manager has access to the issue.

**Main flow:**
1. The shift manager opens the issue.
2. The shift manager reviews the issue information.
3. The shift manager selects one of the permitted statuses:
   - Open
   - Resolved
   - Cannot be resolved onboard
4. The system saves the status change.
5. The system records the change in the issue history.

**Alternative flows:**
- If a user without shift manager permissions attempts to close or finalise an issue, the system denies the action.
- If the issue is outside the shift manager's authorised area, access is denied.

**Postcondition:** The issue has the selected status and the change is recorded.

## 8. Use Case UC-06 – Carry Open Issues to the Next Departure

**Primary actor:** System

**Supporting actor:** Shift Manager

**Goal:** Ensure that unresolved onboard issues are not lost when a departure ends.

**Preconditions:**
- An onboard departure has ended.
- There are issues with the status Open.

**Main flow:**
1. The current departure ends.
2. The system identifies onboard issues that remain Open.
3. The system makes these issues available for follow-up during the next departure.
4. The system preserves the original issue information and history.
5. Authorised staff can continue following up on the issues.

**Alternative flows:**
- Resolved issues are not carried forward as open problems.
- Terminal issues are handled separately and are not linked to vessel departures.

**Postcondition:** Open onboard issues remain available for follow-up, with their history preserved.

## 9. Use Case UC-07 – Identify Recurring Issues

**Primary actor:** System

**Supporting actor:** Route Manager

**Goal:** Identify recurring service problems.

**Preconditions:**
- Relevant issue records exist.
- The records contain category, location and date information.

**Main flow:**
1. The system compares reported issues.
2. The system checks whether issues have the same category.
3. The system checks whether issues have the same location.
4. The system checks whether the issues occurred within a 30-day period.
5. Issues matching all three conditions are identified as recurring.

**Alternative flows:**
- Issues with different categories are not considered a match.
- Issues with different locations are not considered a match.
- Issues outside the 30-day period are not considered a match.

**Postcondition:** Matching recurring issues can be included in the relevant statistics.

## 10. Use Case UC-08 – View Recurring Issue Statistics

**Primary actor:** Route Manager

**Goal:** View the five most frequent recurring problems for each vessel.

**Preconditions:**
- The route manager is logged in.
- Relevant recurring issue data is available.

**Main flow:**
1. The route manager opens the statistics view.
2. The system identifies the vessels within the relevant route.
3. The system calculates recurring issues according to the agreed matching rule.
4. The system displays the five most frequent recurring problems for each vessel.

**Alternative flows:**
- If there is insufficient data, the system indicates that statistics are unavailable or incomplete.

**Postcondition:** The route manager can review recurring problems for each vessel.

## 11. Use Case UC-09 – Publish a Passenger Information Message

**Primary actor:** Shift Manager

**Goal:** Publish information for passengers.

**Preconditions:**
- The shift manager is logged in.
- The shift manager has permission to publish passenger information.

**Main flow:**
1. The shift manager opens the passenger information function.
2. The shift manager writes a message.
3. The system checks that the message contains no more than 200 characters.
4. The shift manager publishes the message.
5. The system makes the message available through the intended passenger information channel.

**Alternative flows:**
- If the message exceeds 200 characters, the system prevents publication and asks the user to shorten it.
- If a user without shift manager permissions attempts to publish a message, the system denies the action.

**Postcondition:** A valid passenger information message has been published by an authorised shift manager.

## 12. Use Case UC-10 – Maintain Issue History

**Primary actor:** System

**Goal:** Preserve issue information and history.

**Preconditions:**
- An issue has been registered.

**Main flow:**
1. The system stores the original issue information.
2. The system records relevant updates and status changes.
3. The system associates changes with the responsible employee account.
4. The system retains issue history for at least one year.

**Postcondition:** Authorised users can access the retained issue history.

## 13. Security and Scope Rules

- Every employee must use an individual account.
- Users may only access information within their authorised area.
- Onboard staff access their assigned vessel.
- Port staff access their assigned terminal.
- Only shift managers may close or finalise issues.
- Only shift managers may publish passenger information messages.
- Passenger information messages may contain a maximum of 200 characters.
- Terminal issues must not be linked to vessel departures.
- Safety reporting is outside the scope of this system and must use the separate safety reporting process.

## 14. Implementation Note

These use cases describe the intended system behaviour based on the customer's confirmed decisions.

They are requirements and design documentation. Their inclusion does not mean that all described functions have already been implemented or tested in the current prototype.
