# 02 – Requirements

## 1. Purpose

The Stena Line Service Log is intended to help employees report, follow up and manage service-related problems onboard vessels and in port terminals.

The system should reduce the risk of problems being lost during shift changes and make recurring service problems easier to identify.

## 2. Functional Requirements

### User Accounts and Access

1. Each employee must use an individual account.
2. Each employee must be able to access the system using their work phone.
3. Users must only access information within their authorised area.
4. Onboard staff must be able to access information about their assigned vessel.
5. Port staff must be able to access information about their assigned terminal.
6. Route managers must be able to view relevant statistics across vessels.
7. Only shift managers may close issues and publish passenger information messages.

### Issue Reporting

8. Employees must be able to report service-related issues.
9. An issue report must include a title, description, category and location.
10. Onboard issues must be connected to the relevant vessel and departure.
11. Terminal issues must be connected to the relevant terminal and must not be linked to a vessel departure.
12. The system must support exactly six issue categories:
    - Cabin
    - Restaurant/Shop
    - Cleaning
    - Signage/Wayfinding
    - Technology/Wi-Fi
    - Other

### Issue Management

13. The system must use exactly three issue statuses:
    - Open
    - Resolved
    - Cannot be resolved onboard
14. Only shift managers may close or finalise issues.
15. Issue updates must be associated with the employee account that made them.
16. Open issues must remain available for follow-up during the next departure.
17. Previous information and issue history must remain accessible when an issue is carried forward.

### Recurring Issues and Statistics

18. The system must identify recurring issues when the same category and location occur within a 30-day period.
19. Issues with different categories or locations must not be considered a match under this rule.
20. Route managers must be able to view the five most frequent recurring problems for each vessel.

### Passenger Information

21. Shift managers must be able to create and publish passenger information messages.
22. Passenger messages must not exceed 200 characters.
23. Users without shift manager permissions must not be able to publish passenger messages.

## 3. Non-Functional Requirements

1. **Usability:** The system should be simple and easy to use during daily operations.
2. **Mobile support:** The interface should work on employees' work phones.
3. **Access control:** Users must only access information and functions they are authorised to use.
4. **Data protection:** User-submitted information must be handled safely.
5. **Traceability:** Relevant issue updates and status changes must be associated with the responsible employee account.
6. **History retention:** Issue history must be retained for at least one year.
7. **Reliability:** The system should preserve reported issues and their history.
8. **Security:** Access restrictions must be enforced by the system, not only by hiding interface elements.

## 4. Operational Rules

1. One shift corresponds to one departure.
2. Each employee has an individual account and work phone.
3. Onboard staff access their assigned vessel.
4. Port staff access their assigned terminal.
5. Terminal problems are managed separately from vessel departures.
6. Only shift managers may close issues and publish passenger messages.
7. Open issues must carry forward to the next departure.
8. Recurring issues are matched by category and location within 30 days.
9. Route managers see the five most frequent recurring problems per vessel.
10. Passenger messages have a maximum length of 200 characters.
11. Issue history is retained for at least one year.

## 5. Success Metrics

1. **Open issue continuity:** 100% of open issues must remain available for follow-up during the next departure.
2. **Recurring issue identification:** 100% of issues matching the agreed category, location and 30-day rule must be identified as recurring.

## 6. Out of Scope

- Safety reporting and safety incidents.
- Replacing Stena Line's existing safety reporting procedures.
- Using this system as a general passenger communication platform beyond the agreed passenger information messages.

## 7. Implementation Note

These requirements describe what the customer expects from the intended system. They do not mean that all requirements are already implemented in the current prototype.

Authentication, permissions, data storage, history retention and other production requirements must be evaluated separately.
