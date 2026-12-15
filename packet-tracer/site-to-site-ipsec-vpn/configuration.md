# Site-to-Site IPsec VPN Configuration

## Overview

This Packet Tracer configuration demonstrates an encrypted Site-to-Site IPsec VPN between the head-office network and Branch 1.

The project report describes the VPN as protecting traffic between:

- Head-office LAN: `192.168.10.0/24`
- Branch 1 LAN: `192.168.20.0/24`

The head-office router is named `R-HQ`, and the Branch 1 router is named `R-BR1`.

## Objective

- Create an encrypted connection between the head office and Branch 1.
- Protect traffic sent between the two LANs across the WAN.
- Verify that the IPsec security association is established.
- Check that protected traffic passes through the tunnel.

## Topology

The topology contains the head-office router, Branch 1 router and an ISP/WAN connection between them.

Add your Packet Tracer topology screenshot to:

`screenshots/topology.png`

## Important security warning

The original project report contains a pre-shared key in its screenshots. That key is intentionally not reproduced here.

The placeholder `<REPLACE_WITH_A_NEW_SECRET>` is used below. If you recreate the lab, set a new lab-only key on both routers. Never publish a real or reused secret in a public repository.

## Head-office router configuration

The following commands are transcribed from the readable configuration screenshot in the report. Replace the key placeholder with a new lab-only value before testing.

```text
enable
configure terminal

access-list 110 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
exit

crypto isakmp key <REPLACE_WITH_A_NEW_SECRET> address 10.2.2.2

crypto ipsec transform-set NB-TS esp-aes 256 esp-sha-hmac

crypto map NB-MAP 10 ipsec-isakmp
 set peer 10.2.2.2
 set transform-set NB-TS
 match address 110
exit

interface gigabitEthernet 0/1
 crypto map NB-MAP
exit

end
```

## Branch 1 router configuration

The branch configuration uses the reverse LAN direction and the head-office peer address.

```text
enable
configure terminal

access-list 110 permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255

crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
 lifetime 86400
exit

crypto isakmp key <REPLACE_WITH_A_NEW_SECRET> address 10.1.1.1

crypto ipsec transform-set NB-TS esp-aes 256 esp-sha-hmac

crypto map NB-MAP 10 ipsec-isakmp
 set peer 10.1.1.1
 set transform-set NB-TS
 match address 110
exit

interface gigabitEthernet 0/1
 crypto map NB-MAP
exit

end
```

**Important:** The same new lab-only pre-shared key must be configured on both routers. The peer addresses and interface names must match your Packet Tracer topology. The commands above reflect the values visible in the report screenshots; check them against your saved Packet Tracer file.

## Configuration explanation

| Command or setting | Purpose |
|---|---|
| `access-list 110` | Identifies traffic between the two LANs that should be protected. |
| `crypto isakmp policy 10` | Defines the IKE Phase 1 policy. |
| `encryption aes 256` | Selects AES-256 encryption for the IKE policy. |
| `hash sha` | Selects SHA authentication/integrity for the IKE policy. |
| `authentication pre-share` | Uses a pre-shared key for peer authentication. |
| `group 5` | Selects the Diffie-Hellman group shown in the report. |
| `lifetime 86400` | Sets the IKE security association lifetime. |
| `crypto ipsec transform-set` | Defines the IPsec encryption and integrity settings. |
| `crypto map` | Connects the peer, transform set and interesting traffic ACL. |
| `crypto map NB-MAP` on the WAN interface | Applies the crypto map to the router interface. |

## Verification

After applying the configuration, generate traffic between devices in the two LANs. Then use the following commands on the routers:

```text
show crypto isakmp sa
show crypto ipsec sa
show crypto map
```

Check that:

- The IKE security association reaches `QM_IDLE` where that state is supported.
- The IPsec security association is active.
- Encapsulation and decapsulation counters increase when protected traffic passes through the tunnel.
- A ping between the branch and head-office test PCs succeeds after the tunnel is established.

Add your own genuine screenshots to:

- `screenshots/hq-router-configuration.png`
- `screenshots/branch-router-configuration.png`
- `screenshots/isakmp-verification.png`
- `screenshots/ipsec-sa-verification.png`
- `screenshots/branch-to-hq-connectivity.png`

## Before-and-after testing

The project report includes a connectivity test before the tunnel was established and a successful ping after the VPN configuration. If you repeat this test, capture both results clearly and label them correctly.

## Limitations

- This is a simulated Packet Tracer lab, not a production VPN deployment.
- The configuration shown here is based on commands visible in the report screenshots. It is not a full device configuration export.
- Interface names, peer addresses and routing must match the actual topology.
- The original report's pre-shared key has been removed from this public documentation.

## Evidence from the project report

The report contains screenshots of the two router configurations, connectivity testing before and after tunnel establishment, and IPsec verification output. Use fresh screenshots from your own Packet Tracer file where possible.
