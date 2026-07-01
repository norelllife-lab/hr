# Vision

Norell HR should be the internal source of truth for people and employments.

The long-term flow:

1. Admin creates a potential employee and enters person and employment details.
2. The system generates an employment agreement with the relevant details.
3. The agreement is sent for signing through Fortnox Arkivplats or a connected signing flow.
4. When both parties have signed, the person becomes ready for provisioning.
5. Norell HR generates the employee number.
6. The employee is created or updated in Fortnox Payroll.
7. The user is created or updated in Microsoft Entra.
8. The same employee number is written to Fortnox and Microsoft.
9. The person can be granted timeclock/personalliggare access when active and assigned to the relevant workplace/team.

Core statuses:

- potential
- onboarding
- pending_signature
- ready_to_provision
- active
- offboarding
- former

The system should favor auditability and traceability. Important changes should be logged with actor, timestamp, old value, new value, and reason where relevant.

