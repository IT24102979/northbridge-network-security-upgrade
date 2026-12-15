# Threat Model: Exploitation of Outdated or Unpatched Branch Systems

## Overview

This threat model looks at the risk created by branch computers and servers that run outdated operating systems or applications. If these systems are not updated, attackers may use known weaknesses to gain access and move towards important systems at head office.

## Assets at risk

- Branch office workstations and servers
- Core banking database and customer data
- Business continuity between branches and head office

The core banking database and customer data are critical assets. Branch systems and connectivity are also important to daily operations.

## Vulnerability

The scenario in the project report identifies several weaknesses:

- There is no formal patch management process.
- Some branch systems use outdated operating systems or applications.
- The bank does not have a proper record of the software running at each branch.
- There is no network segmentation to limit movement from a compromised branch computer.
- There is no IDS/IPS to detect or block the described malicious activity.
- Password reuse among branch staff may allow stolen credentials to be used on other systems.
- Backups of the core banking database have not been tested, so recovery is uncertain.

## Threat actor

The possible threat actors are external cybercriminals or opportunistic attackers who search for systems with known weaknesses. Automated malware, such as worms or botnets, may also spread by exploiting known vulnerabilities.

## Threat

An attacker may exploit a known vulnerability in an unpatched branch system to gain unauthorized access or run malicious code. The compromised system may then be used as a starting point to reach other systems, including systems at head office.

## Exploit

An attacker may target a branch workstation or server that is running outdated software. If the known weakness is exploitable, the attacker may gain access or execute malicious code. Weak segmentation and reused passwords could make further access easier.

## Example attack flow

1. An attacker searches for reachable branch systems.
2. The attacker identifies a workstation or application with outdated software.
3. The attacker uses a known vulnerability to gain access or run malicious code.
4. The attacker may obtain credentials from the compromised system.
5. Reused credentials may provide access to other systems.
6. Without effective network segmentation and intrusion detection, the attacker may move towards head-office systems.

This is a high-level description of the risk, not an instruction for exploiting a real system.

## Possible impact

- Compromise of branch systems
- Exposure of customer financial or personal information
- Disruption to branch operations
- Possible regulatory consequences
- Reputational damage
- A compromised branch computer being used to reach other parts of the organization

## Risk assessment

| Factor | Assessment from the project report |
|---|---|
| Likelihood | Highly likely |
| Impact | Significant |
| Overall risk score | 8/10 |
| Risk level | High |

## Related security controls

The team's combined security plan mapped the following controls to this threat:

- **Network Segmentation:** limits the ability of a compromised branch system to reach critical systems.
- **IDS/IPS Deployment:** helps detect and block suspicious traffic and exploit attempts.
- **Patch Management Program:** reduces known software weaknesses by keeping systems updated.
- **Centralized Logging and Monitoring:** brings events together to support detection and investigation.
- **Security Awareness Training:** encourages staff to report suspicious activity and avoid risky behavior.
- **Backup and Disaster Recovery Plan:** supports recovery if systems or data are damaged.

## Learning outcome

This threat model shows why patch management should be combined with network segmentation, monitoring and tested backups. Updating systems reduces known weaknesses, while the other controls help limit and detect an attack if one system is still compromised.

## Source note

Based on the Threat Model for outdated or unpatched branch systems in the Northbridge Savings & Finance group project report.
