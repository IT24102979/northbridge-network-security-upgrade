# Threat Model: Lack of Centralized Logging and Monitoring

## Overview

This threat model looks at the risk created when network devices and applications keep logs separately, with no central place to review activity. Without centralized monitoring, suspicious actions may not be noticed quickly. It may also be difficult to understand what happened during an incident.

## Assets at risk

- Customer financial and personal data in the core banking database
- Security and audit records
- Staff accounts and credentials
- The bank's regulatory standing and public reputation

## Vulnerability

The project report identifies these weaknesses:

- There is no centralized logging or audit trail.
- Devices and applications keep their logs separately.
- There is no central view of activity across the network.
- Some systems use shared accounts and passwords, making it difficult to identify the person responsible for an action.
- Local logs may be changed or deleted.
- There is no IDS/IPS to help identify scanning or active compromise.

## Threat actor

Possible threat actors include:

- External attackers who have already gained access through another weakness, such as phishing, an unpatched system or a compromised VPN account.
- A malicious insider.
- An external IT contractor who misuses their access.

## Threat

An attacker may remain active inside the network without being detected because events are not collected and reviewed in one place. The organization may also lack the evidence needed to investigate the incident.

## Exploit

Suspicious logins, network scanning and access to systems may go unnoticed when logs are stored separately and are not reviewed together. An attacker may take advantage of this lack of visibility to continue unauthorized activity.

## Example attack flow

1. An attacker gains unauthorized access through another security weakness.
2. The attacker performs suspicious actions inside the network.
3. Individual systems record activity in their own local logs.
4. There is no central system to collect and compare those events.
5. The suspicious activity is not identified in time.
6. The incident is discovered later, when the damage may already be serious.

This is a high-level description of the risk, not an instruction for attacking a real system.

## Possible impact

- Important evidence may be unavailable for an investigation.
- Small incidents may continue and become larger data breaches.
- It may be difficult to identify who performed an action.
- The organization may face compliance or regulatory consequences.
- The incident may cause financial and reputational damage.

## Risk assessment

| Factor | Assessment from the project report |
|---|---|
| Likelihood | Likely |
| Impact | Significant |
| Overall risk score | 7.5/10 |
| Risk level | High |

## Related security controls

The team's combined security plan mapped these controls to this threat:

- **Centralized Logging and Monitoring:** collects events from systems in one place so activity can be reviewed together.
- **Centralized AAA Solution:** supports consistent authentication and creates authentication, authorization and accounting records.
- **IDS/IPS Deployment:** helps detect suspicious network activity and provides alerts that can support monitoring.
- **Incident Response Plan:** defines how staff should review, escalate and respond to alerts.

## Practical demonstration in this project

The Packet Tracer work demonstrates a basic part of centralized logging:

- A central Syslog server is placed at head office.
- Routers and switches are configured to send log messages to that server.
- NTP is configured so network devices can use a common time source.
- The collected logs can be viewed on the Syslog server.

**Limitation:** The project report states that Packet Tracer demonstrates log collection and time synchronization. It does not implement full SIEM alerting or event correlation.

## Learning outcome

Centralized logging improves visibility across a network. NTP is also important because consistent timestamps help an administrator compare events from different devices and understand their order.

## Source note

Based on the Threat Model for lack of centralized logging and monitoring in the Northbridge Savings & Finance group project report.
