# Client profile and operational baseline

Keep one profile and baseline per client. Start with core facts, then add verified context when onboarding, investigations, or client reviews reveal information worth reusing.

Record context that can change classification, scope, containment, or escalation. Add category-specific detail only when it is relevant to the client's environment and alert coverage. Do not duplicate the client's full CMDB, identity inventory, ticket backlog, or case records.

This public repository contains the template only. Completed profiles with live client identities, ranges, systems, contacts, or case details belong in the approved storage location for that client.

Give time-sensitive facts a source and review date. Revalidate or remove outdated information.

## 1. Contacts and responsibilities

- Primary, backup, and after-hours security and IT contacts, including escalation paths
- IT, IAM, endpoint, security, helpdesk, privacy, and project responsibilities
- External administrators, service providers, and consultants, including their authorized scope
- Separation-of-duty, change-control, and security-reporting workflows

## 2. Identity and access

- Administrative roles, authorized administrators, service accounts, and responsible teams
- PIM, MFA, break-glass, Conditional Access, privileged-access, and account-recovery workflows
- Expected authentication methods, familiar locations, managed-device patterns, failure timing, lockouts, and legacy activity
- Employee, contractor, guest, test-account, and service-account lifecycle processes, including sponsors, access duration, and reviews

## 3. Network, devices, and software

- Corporate, VPN, office, remote-work, and partner ranges, plus expected travel, remote-access patterns, and exposed or legacy systems
- Managed platforms, ownership, naming, enrollment, support, update, and replacement workflows
- Expected local identities, privileged groups, administrative devices, and management paths
- Security-relevant approved software, scripts, administration tools, signers, process relationships, and network destinations
- Email, browser, endpoint, and network security controls, including known coverage limits

## 4. Applications, automation, and data

- Important applications, service principals, owners, and current status
- Approved deployment pipelines, automation identities, credential administrators, storage, and rotation practices
- Expected permissions, consent, application roles, and access patterns
- Important or high-risk data repositories, classifications, sharing audiences, transfer patterns, and approved external destinations

## 5. Current operational context

- Active projects, migrations, deployments, maintenance, simulations, testing, and seasonal activity
- Expected change records, deployment rings, access packages, and project windows that may explain alerts

## 6. Exceptions and telemetry gaps

- Verified exceptions, including the behavior, owner, evidence, scope, start date, expiration date, and review date
- Missing or unreliable telemetry and detection gaps that affect investigations
- Unresolved baseline questions that materially affect triage, with an owner and next review date

Revalidate or retire each exception by its review date.
