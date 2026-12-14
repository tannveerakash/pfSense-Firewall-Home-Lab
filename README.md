
# pfSense Firewall and Network Security Home Lab

## Project Overview

This project demonstrates the implementation and validation of a virtual network security environment using pfSense, Oracle VirtualBox, Kali Linux, Ubuntu, and Wireshark.

The primary objective was to establish network segmentation, configure firewall policies, investigate network traffic, and validate permitted and blocked communication through firewall logs and packet captures.

## Project Objectives

- Build an isolated WAN and LAN network environment.
- Configure pfSense as a firewall and router.
- Implement static IP addressing, DHCP, and routing.
- Understand and validate default-deny firewall behavior.
- Configure restricted ICMP firewall rules.
- Investigate permitted and blocked traffic using firewall logs.
- Perform network packet analysis using Wireshark.
- Capture and compare traffic on WAN and LAN interfaces.
- Implement basic system hardening and configuration backup.

## Tools and Technologies

| Tool | Purpose |
|------|---------|
| Oracle VirtualBox | Virtualization and network configuration |
| pfSense CE 2.9.2 | Firewall and routing |
| Kali Linux | External network security testing |
| Ubuntu | Protected internal endpoint |
| Wireshark | Network packet capture and analysis |
| Firefox | pfSense webConfigurator administration |
| NetworkManager | Linux network configuration |
| ICMP | Connectivity and firewall testing |

## Network Architecture

```mermaid
flowchart TD
    A["Kali Linux<br/>192.168.10.100/24"]
    B["External WAN Network<br/>192.168.10.0/24"]
    C["pfSense WAN - em0<br/>192.168.10.1/24"]
    D["pfSense Firewall<br/>Traffic Filtering and Logging"]
    E["pfSense LAN - em1<br/>192.168.1.1/24"]
    F["Internal Network - labnet<br/>192.168.1.0/24"]
    G["Ubuntu<br/>192.168.1.100/24<br/>Wireshark and Firefox"]

    A --> B --> C --> D --> E --> F --> G
```

## IP Addressing and Network Configuration

| Device | Interface | IP Address | Assignment |
|--------|-----------|------------|------------|
| Kali Linux | eth0 | 192.168.10.100/24 | Static |
| pfSense WAN | em0 | 192.168.10.1/24 | Static |
| pfSense LAN | em1 | 192.168.1.1/24 | Static |
| Ubuntu | enp0s3 | 192.168.1.100/24 | DHCP |

### VirtualBox Network Configuration

| Virtual Machine | Adapter | Final Network Mode |
|-----------------|---------|--------------------|
| pfSense | Adapter 1 | Internal Network - WAN |
| pfSense | Adapter 2 | Internal Network - labnet |
| Kali Linux | Adapter 1 | Internal Network - WAN |
| Ubuntu | Adapter 1 | Internal Network - labnet |

### Additional Network Settings

- Subnet mask: 255.255.255.0
- WAN network: 192.168.10.0/24
- LAN network: 192.168.1.0/24
- DHCP range: 192.168.1.100 - 192.168.1.199
- Ubuntu default gateway: 192.168.1.1
- Kali static route: 192.168.1.0/24 via 192.168.10.1

## Project Implementation

### 1. pfSense Installation and Configuration

- Created a pfSense virtual machine in Oracle VirtualBox.
- Installed pfSense Community Edition.
- Assigned WAN and LAN network interfaces.
- Initially used NAT for installation connectivity.
- Reconfigured WAN into an isolated external testing network.
- Configured static IPv4 addresses.
- Enabled DHCP services on the LAN interface.
- Accessed the pfSense webConfigurator through Ubuntu Firefox.

Management address:

    https://192.168.1.1

### 2. Kali Linux Configuration

Configured Kali Linux with a persistent static IPv4 address using NetworkManager.

Network settings:

- IP address: 192.168.10.100/24
- Interface: eth0
- Static route to LAN: 192.168.1.0/24 via 192.168.10.1

Verified the configuration using:

```bash
ip -br addr
ip route
ip neigh show dev eth0
```

### 3. Ubuntu Configuration

- Connected Ubuntu to the protected internal network.
- Received an IPv4 address through pfSense DHCP.
- Verified the assigned IP address and default gateway.
- Tested connectivity to the pfSense LAN interface.

```bash
ip -4 addr
ip route
ping -c 4 192.168.1.1
```

### 4. Default-Deny Firewall Testing

Generated ICMP traffic from Kali Linux toward the pfSense WAN interface.

```bash
ping -c 4 192.168.10.1
```

Initial results:

- Packets transmitted: 4
- Packets received: 0
- Packet loss: 100%

Investigated firewall logs and confirmed that the traffic was blocked by the default-deny IPv4 policy.

### 5. Custom Firewall Rule Configuration

Created a restricted WAN firewall rule to allow ICMP echo requests from Kali Linux to the pfSense WAN address.

Navigation:

    Firewall > Rules > WAN

| Rule Setting | Configuration |
|--------------|---------------|
| Action | Pass |
| Interface | WAN |
| Address Family | IPv4 |
| Protocol | ICMP |
| ICMP Type | Echo Request |
| Source | 192.168.10.100 |
| Destination | WAN Address |
| Logging | Enabled |
| Description | Allow ICMP from Kali to pfSense |

After applying the rule, repeated the connectivity test.

Results:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%

The rule followed the principle of least privilege by permitting only the required source, destination, and protocol.

### 6. Protected LAN Security Testing

Attempted to communicate with the protected Ubuntu endpoint from Kali Linux.

```bash
ping -c 4 192.168.1.100
```

Results:

- Packets transmitted: 4
- Packets received: 0
- Packet loss: 100%

Firewall logs confirmed that the ICMP traffic was blocked by the default-deny policy.

The custom WAN rule permitted communication with the firewall itself without permitting access to the protected Ubuntu endpoint.

### 7. Firewall Log Analysis

Accessed firewall logs through:

    Status > System Logs > Firewall

Applied filters based on:

- Source IP address
- Destination IP address
- Network interface
- Protocol
- Firewall action

Identified both permitted and blocked ICMP traffic and correlated firewall decisions with connectivity test results.

### 8. Wireshark Installation and Packet Analysis

Installed Wireshark on Ubuntu.

Because the final lab network was isolated, temporarily enabled an additional NAT adapter to download the required packages.

Disabled the temporary adapter after installation to restore the isolated network architecture.

Captured traffic on the enp0s3 interface using the following display filter:

```text
icmp
```

Analyzed the following packet characteristics:

- Source and destination IP addresses
- Source and destination MAC addresses
- ICMP echo requests
- ICMP echo replies
- ICMP identifiers
- Sequence numbers
- Checksums
- Time to Live (TTL)
- Packet and frame lengths

| ICMP Field | Echo Request | Echo Reply |
|------------|--------------|------------|
| Type | 8 | 0 |
| Code | 0 | 0 |
| Captured Frame Length | 98 bytes | 98 bytes |

Successfully observed four echo requests and four echo replies.

### 9. pfSense WAN Packet Capture

Accessed:

    Diagnostics > Packet Capture

Configured packet capture on the WAN interface using an ICMP protocol filter.

Generated ICMP traffic from Kali toward Ubuntu.

Observed four ICMP echo requests arriving on the WAN interface without corresponding echo replies.

### 10. LAN Positive Control Testing

Performed a positive control experiment to verify that LAN packet capture was functioning correctly.

Generated known permitted traffic from Ubuntu toward pfSense.

```bash
ping -c 4 192.168.1.1
```

Successfully captured:

- 4 ICMP echo requests
- 4 ICMP echo replies
- 8 total ICMP packets

This established that the LAN capture mechanism was functioning correctly.

### 11. Blocked Traffic LAN Capture

Repeated the Kali-to-Ubuntu connectivity test using the validated LAN packet capture settings.

Results:

- Four ICMP requests observed on WAN during WAN testing.
- No matching ICMP packets observed on LAN during the final repeated test.
- 100% packet loss from Kali to Ubuntu.

These observations, together with the firewall logs, validated that the tested traffic was blocked by pfSense.

## Experimental Results

| Test Scenario | Packets Sent | Replies | Packet Loss | Result |
|---------------|--------------|---------|-------------|--------|
| Kali to pfSense before allow rule | 4 | 0 | 100% | Blocked |
| Kali to pfSense after allow rule | 4 | 4 | 0% | Allowed |
| Kali to Ubuntu | 4 | 0 | 100% | Blocked |
| Ubuntu to pfSense | 4 | 4 | 0% | Allowed |

### Packet Capture Results

| Capture | Observed Traffic |
|---------|------------------|
| Ubuntu Wireshark capture | 8 ICMP packets |
| pfSense WAN blocked traffic capture | 4 ICMP requests |
| pfSense LAN positive control | 8 ICMP packets |
| pfSense LAN blocked traffic capture | 0 matching packets |

WAN and LAN blocked-traffic captures were conducted in separate repeated tests rather than simultaneously.

## Troubleshooting and Problem Solving

| Issue | Resolution |
|-------|------------|
| pfSense installation shell error | Successfully rebooted into the installed system |
| Missing LAN interface | Manually assigned the LAN interface |
| Kali missing IPv4 address | Configured a persistent NetworkManager profile |
| Invalid next-hop gateway | Corrected static IP addressing and routing |
| Kali connectivity failure | Investigated default-deny firewall logs |
| Firewall log filters returned no results | Corrected filter configuration |
| Ubuntu package download failure | Temporarily enabled a NAT adapter |
| Wireshark capture displayed no traffic | Restarted capture and generated fresh traffic |
| Initial LAN capture was empty | Simplified capture filters and performed positive control testing |
| Unsaved packet capture | Recreated and saved the capture |

## Security Hardening

Performed a final security configuration review.

- Reviewed WAN, LAN, and Floating firewall rules.
- Verified HTTPS administration configuration.
- Verified that SSH was disabled.
- Verified that SSH agent forwarding was disabled.
- Changed the administrator password.
- Exported an encrypted firewall configuration backup.
- Retained the default-deny policy for unmatched inbound traffic.

Sensitive configuration backups and administrator credentials are excluded from this repository.

## Screenshots and Evidence

Project screenshots and reviewed packet capture files will be organized in dedicated repository directories.

Evidence will include:

- VirtualBox network configuration
- pfSense dashboard
- WAN and LAN interface configuration
- Kali Linux network configuration
- Ubuntu network configuration
- Firewall rules
- Blocked and permitted traffic logs
- Wireshark packet analysis
- WAN packet captures
- LAN positive control testing
- Blocked traffic verification
- Security hardening settings

## Skills Demonstrated

- Network Security
- Firewall Administration
- Network Segmentation
- Stateful Packet Filtering
- TCP/IP Networking
- IPv4 Addressing and Subnetting
- DHCP and Static Routing
- ICMP and ARP Analysis
- Firewall Log Investigation
- Wireshark Packet Analysis
- Linux Network Administration
- Virtualization
- System Hardening
- Network Troubleshooting
- Security Configuration Backup

## Project Scope and Limitations

This project was conducted within an isolated virtual laboratory for educational purposes.

Testing focused on controlled ICMP traffic and firewall policy validation. Comprehensive TCP/UDP testing, denial-of-service protection, intrusion detection, and configuration restoration testing were outside the completed project scope.

## Conclusion

This project provided hands-on experience in deploying and configuring a network firewall, implementing network segmentation, investigating security logs, and validating firewall behavior through packet-level analysis.

The successful validation of permitted and blocked ICMP traffic demonstrated the practical application of default-deny policies, least privilege, network isolation, and evidence-based security testing.

## Author

**Tanveer Akash Matha**

Master's in Cybersecurity | Wright State University

[LinkedIn](https://www.linkedin.com/in/tanveer-akash-matha-4ab335204/) |
[GitHub](https://github.com/tannveerakash)





#### pfSense Setup Wizard

![pfSense Setup Wizard](01-installation/pfsense-setup-wizard.png)

#### pfSense Dashboard

![pfSense Dashboard](01-installation/pfsense-dashboard-overview.png)





#### Ubuntu IP Configuration and Connectivity

![Ubuntu Network Configuration](02-network-configuration/ubuntu-ip-routing-and-ping.png)





#### Initial Blocked ICMP Traffic

![Blocked ICMP Traffic](03-firewall-rules/kali-icmp-blocked.png)

#### Default-Deny Firewall Logs

![Default Deny Logs](04-firewall-logs/pfsense-default-deny-logs.png)






#### Custom WAN Firewall Rule

![ICMP Allow Rule](03-firewall-rules/pfsense-icmp-allow-rule.png)

#### Firewall Rule Configuration

![WAN Rule Configuration 1](03-firewall-rules/pfsense-wan-rule-configuration-01.png)

![WAN Rule Configuration 2](03-firewall-rules/pfsense-wan-rule-configuration-02.png)

#### Successful Connectivity After Applying the Rule

![Allowed ICMP Traffic](03-firewall-rules/kali-icmp-allowed.png)

#### Permitted Traffic Logs

![Allowed ICMP Logs](04-firewall-logs/pfsense-icmp-allowed-logs.png)






#### Blocked Kali-to-Ubuntu Traffic

![Blocked WAN to LAN Ping](06-packet-capture/kali-wan-to-lan-ping-test.png)

#### Firewall Evidence of Blocked Traffic

![Blocked Traffic Logs](04-firewall-logs/pfsense-kali-to-ubuntu-blocked-logs.png)






#### Firewall Log Overview

![Firewall Logs](04-firewall-logs/pfsense-firewall-log-overview.png)






#### ICMP Packet Capture

![Wireshark ICMP Capture](05-wireshark-analysis/wireshark-icmp-capture.png)

#### ICMP Echo Reply Analysis

![ICMP Reply Analysis](05-wireshark-analysis/wireshark-icmp-reply-analysis.png)






#### Blocked Traffic Captured on WAN

![WAN Packet Capture](06-packet-capture/pfsense-wan-blocked-capture.png)






#### Initial LAN Capture

![Initial LAN Capture](06-packet-capture/pfsense-lan-blocked-capture.png)

The initial empty capture required additional validation through a positive control experiment.

#### Successful Positive Control

![LAN Positive Control](06-packet-capture/pfsense-lan-positive-control.png)






#### Final LAN Packet Capture

![Final Blocked LAN Capture](06-packet-capture/pfsense-lan-final-blocked-capture.png)

#### Final Connectivity Verification

![Final Blocked Ping](06-packet-capture/kali-final-blocked-ping.png)






#### Final WAN Firewall Rules

![Final WAN Rules](03-firewall-rules/pfsense-wan-firewall-rules.png)

#### Final LAN Firewall Rules

![Final LAN Rules](03-firewall-rules/pfsense-lan-firewall-rules.png)
