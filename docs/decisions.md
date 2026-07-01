# Decisions

## 2026-07-02: Norell Core Naming

`Norell Core` is the umbrella name for internal systems and integrations.

Inside the `Norells` GitHub organization, repository names should be short domain names:

- hr
- timeclock
- wce

Use `norell-x` prefixes only when a repository lives outside the `Norells` organization or needs to be portable as a standalone product.

## 2026-07-02: HR As Source Of Truth

Norell HR should be the source of truth for:

- people
- employments
- employee numbers
- employment status
- links to Fortnox and Microsoft

Fortnox and Microsoft should be updated from HR, not treated as the primary source of truth for the shared employee identity.

## 2026-07-02: Timeclock Relationship

Timeclock should initially be a module or consumer of the HR people registry.

Do not build HR and timeclock as separately synchronized systems before the HR model is stable.

## 2026-07-02: Person Data

Person-level data and employment-level data should be separated.

Examples:

- name and personal identity belong to the person
- employment type and start date belong to the employment

## 2026-07-02: Auditability

The system should log important changes.

For legally sensitive modules such as personalliggare, events should be append-only. Corrections should be recorded as new events rather than silently overwriting historical rows.
