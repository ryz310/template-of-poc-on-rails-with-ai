# Security

## Current

No application, authentication, authorization, secret store, production environment, dependency manifest, CI security check, data classification, or security runbook exists.

## Decision: application baseline

- Start authentication with the Rails Authentication generator unless product requirements demand a different mechanism.
- Preserve Rails defaults for CSRF protection, output escaping, secure cookies, parameter filtering, and strong parameters.
- Define authorization explicitly when roles, ownership, tenancy, or protected resources are known. Authentication does not by itself provide authorization.
- Keep secrets out of Git. Supply runtime secrets through encrypted Rails credentials and/or the deployment environment according to the eventual operational design.
- Grant database, object-store, deploy, and monitoring credentials the least privileges practical.
- Avoid sensitive values and unnecessary personal data in logs, events, exceptions, URLs, and job arguments.

## Dependency and code security

Prefer `bin/ci` as the security-check entry point once the app exists. Expected checks include Brakeman, bundler-audit, and the relevant importmap/frontend audit in addition to tests and linting. Pin and review dependencies using the package manifests generated for the actual app; do not claim these tools are installed before they are checked in.

Use supported Ruby/Rails releases and keep security updates routine. Any exception needs an owner and a removal date or trigger.

## Operational security

Production design must document TLS termination, host access, firewall rules, credential rotation, backup encryption and restore tests, incident access, and security update responsibility. Provider consoles may initially create resources, but access and recovery procedures must be documented.

## Unknown / TODO

- User identity lifecycle, login methods, password/reset/session policy, and account recovery
- Roles, permissions, resource ownership, and tenant isolation
- Data classification, privacy/regulatory obligations, retention, export, and deletion
- Secret manager and credential rotation schedule
- Host hardening, access ownership, and audit requirements
- Vulnerability response and incident process
- Backup encryption, RPO/RTO, and restore-test schedule
