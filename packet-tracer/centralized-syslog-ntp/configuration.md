# Centralized Syslog and NTP Configuration

## Overview

This Packet Tracer configuration demonstrates centralized log collection and time synchronization.

The network uses a Syslog server at head office. Routers and switches send their log messages to this server. Network devices also use the NTP service on the server as a common time source.

This helps an administrator review events from different devices and compare their timestamps.

## Objective

- Collect network device log messages in one central location.
- Use a common time source for network devices.
- Make it easier to review events from routers and switches.

## Topology

The topology shown in the project report includes:

- Head-office router
- Branch router
- ISP router
- Head-office switch
- Branch switch
- Central server named `SRV-LOG`
- PCs at the head office and branch

The report uses `192.168.10.10` as the Syslog and NTP server address.

Add your topology screenshot to:

` screenshots/topology.png `

## Server setup

In Cisco Packet Tracer:

1. Open the server named `SRV-LOG`.
2. Open the Services tab.
3. Enable the Syslog service.
4. Enable the NTP service.
5. Confirm that the server uses the expected network address.

Add a screenshot showing both services enabled to:

` screenshots/server-services.png `

## Router configuration

The following commands are readable in the project report's configuration evidence. The report shows the head-office router using the central server address.

```text
enable
configure terminal
logging host 192.168.10.10
logging trap informational
ntp server 192.168.10.10
end
```

Apply the equivalent logging and NTP settings to the other network devices that should send logs to the central server. Check the device names and interface configuration in your own Packet Tracer topology.

## Switch configuration

The report also shows the head-office switch configured to use the same Syslog and NTP server.

```text
enable
configure terminal
service timestamps log datetime msec
logging host 192.168.10.10
logging trap informational
ntp server 192.168.10.10
end
```

**Note:** The report screenshot clearly shows the timestamp, logging host and NTP commands on the switch. The logging trap command is included as a configuration setting shown in the report's router configuration evidence. Check command support on your Packet Tracer device model.

## Verification

Use the following commands on supported Cisco IOS devices:

```text
show logging
show ntp status
show clock
```

Check that:

- The device is configured to send logs to the central server.
- The Syslog service receives messages from network devices.
- The device clock is synchronized with the configured NTP source, where supported.

Add your genuine verification screenshots to:

- `screenshots/syslog-verification.png`
- `screenshots/ntp-verification.png`

Add a screenshot of the Syslog server displaying received messages to:

`screenshots/received-syslog-messages.png`

## Expected result

Network devices send their log messages to the central Syslog server. NTP provides a shared time reference so events can be compared more accurately.

## Limitations

- This is a Packet Tracer simulation.
- The demonstration covers basic centralized log collection and time synchronization.
- The project report states that SIEM alerting and event correlation are not implemented in this Packet Tracer configuration.
- A central Syslog server alone does not provide the full features of a Security Information and Event Management platform.

## Evidence from the project report

The original report includes topology, server service settings, device configuration, verification and Syslog screenshots. The commands above are transcribed from the readable parts of those screenshots. They are not a complete exported configuration file.

## Security note

Do not upload screenshots that show real passwords, private keys, pre-shared keys or personal information.
