# Architecture

Norell HR should start as one modular application, not several separate services.

Recommended shape:

```text
norell-hr/
  app/
    core/
      config
      db
      audit
    people/
      registry
      identities
    employments/
      lifecycle
      employee_numbers
    onboarding/
      cases
      forms
      contracts
      signing
    integrations/
      fortnox
      microsoft
      teams
    timeclock/
      access
      ledger
      reports
```

Start as a modular monolith:

- one repository
- one database
- one backend
- separate modules by domain

This avoids building internal sync between HR and timeclock before the people model is stable.

Potential later split:

```text
norell-hr = source of truth
norell-timeclock = separate app consuming Norell HR API
```

For the first implementation, timeclock should be a module inside HR or share the same people/employment database.

## Data Model Direction

Important entities:

- people
- employments
- external_identities
- onboarding_cases
- documents
- audit_events
- timeclock_ledger_events

Employment-specific fields such as employment type, start date, role, workplace, salary type, and salary amount should belong to employments, not directly to people.

External IDs should be modeled separately so the same person can be linked to Fortnox, Microsoft, Teams, and future systems.

