# A&B Hospital — Identity and Access Management (IAM) Lab

## Project Overview

This project documents a hands-on Identity and Access Management lab built in a personal virtual environment. The scenario uses a fictional healthcare organization, A&B Hospital, to practice foundational identity administration and access-control concepts.

The goal is to demonstrate how directory services, user and group management, access permissions, and security controls can support a structured identity lifecycle.

> **Lab status:** In progress. This README is the project overview. Individual implementation details, screenshots, configurations, and test results will be added as each phase is completed.

## Lab Objectives

- Build and document an on-premises Active Directory environment.
- Organize identities and resources to reflect a practical hospital structure.
- Practice user and group administration.
- Apply role-based access control (RBAC) and least-privilege principles.
- Explore Group Policy and baseline security settings.
- Test access and document expected versus observed results.
- Explain the security purpose and business impact of each configuration.

## Environment

| Component | Lab configuration |
|---|---|
| Organization | A&B Hospital (fictional lab scenario) |
| Domain | `hosplab.iam` |
| Domain controller | `HOSP-DC01` |
| Server operating system | Windows Server 2022 |
| Directory service | Active Directory Domain Services (AD DS) |
| Client | Windows 11 workstation joined to the domain |
| Virtualization | Hyper-V |
| Cloud identity platform | Personal Microsoft Entra ID tenant (separate environment) |

**Scope note:** The on-premises Active Directory lab and the personal Microsoft Entra ID tenant are separate environments unless a future phase explicitly configures and documents an integration. No real patient information or production credentials are used.

## Project Structure

```text
AB-Hospital-IAM-Lab/
├── README.md
├── 01-Infrastructure/
├── 02-Active-Directory/
├── 03-User-Provisioning/
├── 04-Access-Control-RBAC/
├── 05-Group-Policy/
├── 06-Security-Testing/
└── screenshots/
```

## Implementation Phases

### 01 — Infrastructure

- [x] Install and configure Windows Server 2022.
- [x] Install Active Directory Domain Services.
- [x] Promote the server to a domain controller.
- [x] Create the `hosplab.iam` domain.
- [x] Configure the Windows 11 client to use the domain controller for DNS.
- [x] Join the Windows 11 client to the domain.
- [ ] Add network and virtual-machine diagrams.
- [ ] Document key configuration screenshots.

### 02 — Active Directory Structure

- [ ] Design organizational units (OUs) for the fictional hospital.
- [ ] Create and document the OU structure.
- [ ] Explain the purpose of each OU and how it supports administration.

### 03 — User Provisioning

- [ ] Create representative test user accounts.
- [ ] Document account naming conventions and required attributes.
- [ ] Practice onboarding, changes, disabling, and offboarding.
- [ ] Record validation steps and results.

### 04 — Access Control and RBAC

- [ ] Define sample job roles and access requirements.
- [ ] Create security groups aligned to those roles.
- [ ] Assign access through groups rather than directly to individual users where appropriate.
- [ ] Validate least-privilege access with positive and negative tests.

### 05 — Group Policy

- [ ] Identify suitable workstation and user security settings.
- [ ] Create and link test Group Policy Objects (GPOs).
- [ ] Verify policy application on the Windows 11 client.
- [ ] Document the security rationale and test results.

### 06 — Security Testing

- [ ] Test authorized and unauthorized access scenarios.
- [ ] Review account and group configurations.
- [ ] Document findings, remediation, and retest results.

## Evidence and Documentation

Screenshots and supporting notes will be stored in the `screenshots/` folder and the relevant phase folders. Screenshots will be reviewed to avoid exposing passwords, tokens, personal information, tenant secrets, or other sensitive data.

Each completed phase should document:

1. Objective
2. Environment and prerequisites
3. Configuration steps
4. Evidence (sanitized screenshots or command output)
5. Validation and test results
6. Security relevance
7. Lessons learned

## Skills Demonstrated

- Windows Server 2022 administration
- Active Directory Domain Services
- DNS fundamentals
- Domain joining and workstation configuration
- Identity and account administration
- User and group lifecycle concepts
- Role-based access control
- Least privilege
- Group Policy
- Access validation and security documentation

Only mark a skill or phase complete after the configuration has been performed and its result has been verified.

## Disclaimer

This is an educational portfolio project conducted in a personal lab using fictional organizational data. It is not affiliated with a real hospital and does not represent production deployment experience.
