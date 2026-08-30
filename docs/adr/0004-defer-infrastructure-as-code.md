# ADR-0004: Defer Infrastructure as Code

## Status

Accepted; implementation pending.

## Context

At the 0→1 stage, a small number of infrastructure resources can be created faster in provider consoles. Introducing Terraform/OpenTofu or Ansible before the environment shape is known adds tooling and abstraction without necessarily improving recovery.

## Decision

Do not require Terraform, OpenTofu, or Ansible initially. Permit manual creation of VPS, DNS, firewall, object-storage, and similar resources. Version Kamal configuration, a small idempotent server-bootstrap script where needed, and infrastructure/recovery instructions.

Optimize for the ability to reconstruct service from the Git repository, deployment configuration, bootstrap instructions/scripts, separately managed secrets, and verified database backups—not for an arbitrary IaC coverage percentage.

## Rationale

This preserves delivery speed while making recovery work explicit. It also avoids encoding an unstable infrastructure shape in a new tool too early.

## Consequences

- Manual changes can drift and require disciplined documentation and ownership.
- Recovery procedures and backups must be tested; a document alone is not evidence of recoverability.
- Docker installation or other work already correctly handled by Kamal must not be duplicated in bootstrap automation.
- Terraform and OpenTofu remain open future choices; provider quality matters.

## Revisit when

- staging and production need equivalent infrastructure replication
- hosts split into multiple roles or resource count grows materially
- managed databases, load balancers, VPCs, subnets, security groups, DNS, storage, or IAM make manual reconstruction error-prone
- environment reproducibility becomes a delivery or compliance requirement
- an SLO requires full infrastructure reconstruction within a defined short period

At that point compare OpenTofu and Terraform, including the chosen provider's feature coverage, maintenance quality, state migration, and team familiarity.
