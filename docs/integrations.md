# Integrations

Norell HR should integrate with Fortnox and Microsoft, but Norell HR should own the internal employee number and employment lifecycle.

## Fortnox

Expected responsibilities:

- employee/person data in Payroll
- personal identity data where legally needed
- signed documents or archived agreements via Arkivplats if feasible
- future salary/export integration

Fortnox OAuth notes from support:

- Authorization URL includes requested scopes.
- Scopes in the URL must also be enabled on the integration in the developer portal.
- After approval, Fortnox redirects to the configured redirect URI with an auth code.
- Auth code must be exchanged within 10 minutes.
- Access token is valid for 60 minutes.
- Refresh token is valid for 45 days.
- Each refresh token use returns a new refresh token and invalidates the old one.
- For server integrations, service account plus client credentials is preferred if available.
- Service account approval requires a Fortnox system administrator.
- Service account flow uses `account_type=service` in the Authorization URL.

Likely scopes for initial validation:

- companyinformation
- salary

## Microsoft

Expected responsibilities:

- Entra user identity
- Microsoft user id
- employeeId field set to the Norell HR employee number
- Teams membership for workplace/team permissions

The employee number should be written to Microsoft `employeeId`, not personal identity number.

## Timeclock

Timeclock should consume HR state:

- person is active
- employment is active
- person has required team/workplace access
- person has a valid PIN policy

The timeclock/personalliggare ledger should remain append-only and auditable.

