# Case 01 — Evidence

This directory contains supporting screenshots and diagnostic logs collected during the investigation of the Eltex NTU-RG-5420G-Wac repurposed as a Wi-Fi access point.

The files are provided as supporting evidence for the five articles in this case study. Original filenames have been replaced with descriptive names for clarity. Files selected for publication have been reviewed and redacted where necessary.

## Evidence Files

### 1. Device and Router Configuration

| File | Description | Related posts |
|---|---|---|
| [eltex-device-information-redacted.jpg](eltex-device-information-redacted.jpg) | Eltex device identification information with sensitive identifiers redacted | Part 1 |
| [eltex-firmware-and-system-information.jpg](eltex-firmware-and-system-information.jpg) | Firmware and system information | Part 1 |
| [eltex-lan-interface-settings.jpg](eltex-lan-interface-settings.jpg) | Eltex LAN interface configuration | Parts 1–2 |
| [eltex-lan-port-status.jpg](eltex-lan-port-status.jpg) | LAN port status | Parts 1–2 |
| [eltex-lan-security-and-igmp-settings.jpg](eltex-lan-security-and-igmp-settings.jpg) | LAN security and IGMP settings | Part 2 |
| [eltex-wan-configuration-redacted.jpg](eltex-wan-configuration-redacted.jpg) | Eltex WAN configuration with sensitive information redacted | Parts 1–2 |
| [archer-connected-devices-redacted.jpg](archer-connected-devices-redacted.jpg) | Archer connected devices list | Parts 1–2 |
| [archer-dhcp-client-list-redacted.jpg](archer-dhcp-client-list-redacted.jpg) | Archer DHCP client list | Parts 1–2 |
| [archer-dhcp-reservations-redacted.jpg](archer-dhcp-reservations-redacted.jpg) | Archer DHCP reservations | Part 2 |
| [router-led-status.jpg](router-led-status.jpg) | Router and Eltex LED status | Part 1 |

### 2. Network Connectivity and Routing

| File | Description | Related posts |
|---|---|---|
| [lan-scan-and-eltex-ping.jpg](lan-scan-and-eltex-ping.jpg) | LAN scan and connectivity test to the Eltex | Parts 1–2 |
| [linux-interface-and-route-status.jpg](linux-interface-and-route-status.jpg) | Linux network interface and route information | Parts 2–3 |
| [linux-ip-addresses-and-gateway-test.jpg](linux-ip-addresses-and-gateway-test.jpg) | IP address configuration and gateway connectivity test | Parts 2–3 |
| [linux-ip-routing-and-connectivity.jpg](linux-ip-routing-and-connectivity.jpg) | IP routing and connectivity diagnostics | Parts 2–3 |
| [ipv6-routing-diagnostic.txt](ipv6-routing-diagnostic.txt) | IPv6 routing diagnostic output | Parts 2–3 |
| [gateway-public-dns-and-ipv6-ping-tests.jpg](gateway-public-dns-and-ipv6-ping-tests.jpg) | Gateway, public DNS and IPv6 connectivity tests | Parts 2–3 |
| [wired-access-and-management-tests.txt](wired-access-and-management-tests.txt) | Wired access and device management troubleshooting | Parts 1–3 |
| [firefox-management-interface-connectivity-error.jpg](firefox-management-interface-connectivity-error.jpg) | Firefox management-interface connectivity error | Parts 1–2 |

### 3. DNS Investigation and Connectivity Checks

| File | Description | Related posts |
|---|---|---|
| [connectivity-check-redirect.txt](connectivity-check-redirect.txt) | Connectivity-check HTTP redirect results | Parts 3–4 |
| [dns-explicit-public-resolver-test.txt](dns-explicit-public-resolver-test.txt) | Explicit DNS query tests against public resolvers | Parts 3–4 |
| [dns-public-server-interception-tests.txt](dns-public-server-interception-tests.txt) | Tests investigating DNS interception when using public DNS servers | Parts 3–4 |
| [dns-resolution-and-wizard-redirect.txt](dns-resolution-and-wizard-redirect.txt) | DNS resolution results and redirection to the Eltex setup wizard | Parts 3–4 |
| [dns-system-resolver-capture.txt](dns-system-resolver-capture.txt) | System resolver DNS test output | Parts 3–4 |
| [dns-system-resolver-packet-capture.txt](dns-system-resolver-packet-capture.txt) | Packet capture of system resolver DNS requests and responses | Parts 3–4 |
| [public-dns-and-hostname-resolution-tests.jpg](public-dns-and-hostname-resolution-tests.jpg) | Public DNS and hostname resolution test results | Parts 3–4 |
| [ethernet-capture-setup-redacted.jpg](ethernet-capture-setup-redacted.jpg) | Ethernet packet-capture setup with sensitive details redacted | Parts 3–4 |
| [ethernet-http-redirect-capture.jpg](ethernet-http-redirect-capture.jpg) | Ethernet packet capture showing HTTP redirection | Parts 3–4 |
| [ethernet-http-traffic-capture.jpg](ethernet-http-traffic-capture.jpg) | Ethernet HTTP traffic capture | Parts 3–4 |

### 4. Wireless Configuration and Environment

| File | Description | Related posts |
|---|---|---|
| [android-wifi-connection-details.jpg](android-wifi-connection-details.jpg) | Android Wi-Fi connection details | Parts 1–2, 5 |
| [wifi-scan-2ghz-redacted.jpg](wifi-scan-2ghz-redacted.jpg) | 2.4 GHz Wi-Fi environment scan with identifying details redacted | Part 5 |

### 5. ISP and Optical Connection Status

| File | Description | Related posts |
|---|---|---|
| [isp-optical-connection-status.jpg](isp-optical-connection-status.jpg) | ISP optical connection status displayed during troubleshooting | Parts 1–3 |

---

## Evidence Usage

Evidence files are referenced directly from the relevant articles. The same file may support multiple posts and is stored only once.

The related-post references indicate where the evidence may be useful; they do not imply that every file must be embedded in every article.

## Sanitization

Files selected for publication were reviewed for sensitive information.

Where applicable, screenshots were redacted to remove identifying information such as device identifiers and network names.

Private IP addresses are retained where they are useful for understanding the network topology and troubleshooting results.

Original unredacted source files and the full investigation archive are not included in this directory.

## Important

The evidence documents observations and test results from the investigation. Not every hypothesis discussed in the articles was conclusively confirmed.

The articles distinguish observed behavior, verified test results, hypotheses, and unfinished experiments.
