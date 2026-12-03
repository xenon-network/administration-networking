# Case 01: Repurposing an Eltex NTU-RG-5420G-Wac as a Wi-Fi Access Point

**Series:** Home Network Troubleshooting & Configuration  
**Part 3:** Connected, but No Internet — Investigating IPv6, DNS, and Traffic Forwarding  
**Device:** Eltex NTU-RG-5420G-Wac  
**Primary Router:** TP-Link Archer C6

---

## 1. The New Problem: Wi-Fi Connected, but No Internet

By this stage, the basic access-point configuration was in place.

The Eltex had a static management address, DHCP was disabled on it, and the Archer C6 remained responsible for assigning addresses to network clients.

The laptop and phone could connect to the Eltex Wi-Fi network. However, both devices reported problems with Internet access:

- Linux NetworkManager displayed a question mark on the network icon.
- Android showed `Connected, no internet`.
- Web pages did not load reliably.
- The Eltex management interface remained accessible.
- Communication with the primary router worked.

This was an important change in the investigation.

The original configuration problem was no longer the main obstacle. We now had to identify why clients could join the network and communicate locally but could not reliably access Internet services.

Instead of changing more router settings immediately, we started separating the network into individual layers and testing each one.

---

## 2. Confirming That the Bridge and DHCP Were Working

The first question was whether clients connected to the Eltex were actually receiving their network configuration from the Archer C6.

The laptop's connection details showed:

| Parameter | Observed value |
|---|---|
| Client IP address | `192.168.1.190` |
| Default gateway | `192.168.1.1` |
| DHCP server | Archer C6 |
| Eltex management address | `192.168.1.2` |

The client had received an address from the Archer's DHCP pool.

We also tested communication with the primary router:

```bash
ping -c 3 192.168.1.1
```

The gateway responded successfully, with approximately 5 ms latency.

This established several important facts:

1. The laptop was successfully associated with the Eltex Wi-Fi network.
2. DHCP requests were reaching the Archer C6.
3. The Eltex was forwarding client traffic to the primary LAN.
4. The client could communicate with its default gateway.

The bridge was therefore functioning at the basic Layer 2 level.

The absence of the Eltex itself from the Archer's DHCP client list was not a problem: the access point used its static management address and did not need a DHCP lease.

At this point, there was little reason to continue changing the LAN address or DHCP configuration.

---

## 3. Checking Whether Internet Routing Worked

The next step was to distinguish between an Internet routing problem and a DNS problem.

A connection to a public IP address does not require domain name resolution.

We tested it directly:

```bash
ping -c 3 1.1.1.1
```

The request succeeded:

- Approximately 82 ms latency.
- TTL value: 57.
- Replies were received from the external destination.

This was an important finding.

The laptop could reach an external IPv4 address through the Archer C6. The primary router was forwarding traffic to the Internet.

We then compared this with a hostname-based test:

```bash
ping -c 3 example.com
```

The result was unexpected: the hostname was resolved to a link-local IPv6 address rather than to a normal public address.

The two tests were producing different results:

| Test | Result |
|---|---|
| Ping `192.168.1.1` | Successful |
| Ping `1.1.1.1` | Successful |
| Ping `example.com` | Resolved to an unexpected local IPv6 address |
| Web browsing | Not working reliably |

![Linux IP routing and connectivity tests](evidence/linux-ip-routing-and-connectivity.jpg)

This shifted our attention toward DNS and IPv6.

---

## 4. The First IPv6 Hypothesis

The Eltex LAN configuration contained the following IPv6-related parameters:

- IPv6 address: `fe80::1`
- IPv6 DNS Mode: `HGWProxy`

The initial hypothesis was that the Eltex was advertising itself as an IPv6 DNS server.

Because the optical connection was not active, the Eltex had no working GPON Internet connection. If clients were being directed to the Eltex for DNS resolution, they could receive incorrect answers or fail to resolve public domains.

The address `fe80::1` was particularly interesting because it is a link-local IPv6 address.

We checked the Linux connection configuration and IPv6 routing table:

```bash
nmcli con mod Elty ipv6.method auto
nmcli con up Elty

ip -6 route
```

However, the result complicated the diagnosis.

There was no default IPv6 route through the Eltex.

Instead, the routing table contained:

```text
fdfe:dcba:9877::/126 dev happ-xray
fe80::/64 dev happ-xray
fe80::/64 dev wlp0s20f3
default dev happ-xray metric 1
```

![Linux interface and route status](evidence/linux-interface-and-route-status.jpg)

![Gateway, public DNS and IPv6 ping tests](evidence/gateway-public-dns-and-ipv6-ping-tests.jpg)

The `happ-xray` interface had its own default IPv6 route.

This meant that IPv6 tests could be affected by the local tunnel rather than by the physical network.

For example, an earlier test:

```bash
ping -6 -c 2 2606:4700:4700::1111
```

returned replies with approximately 0.2 ms latency.

That result did not establish working IPv6 Internet connectivity. The traffic was being routed through the local tunnel interface.

**Investigation lesson:** A successful command is not necessarily proof of the condition we are trying to test. We must first understand which interface and route are actually carrying the traffic.

We therefore stopped treating the initial IPv6 routing hypothesis as confirmed.

---

## 5. Inspecting DNS Configuration

The next step was to inspect which DNS servers Linux believed it should use.

```bash
resolvectl status wlp0s20f3
```

The output showed:

```text
Link 2 (wlp0s20f3)

Current DNS Server: 192.168.1.1
DNS Servers: 192.168.1.1
Default Route: yes
```

The laptop was configured to use the Archer C6 as its DNS server.

However, a DNS server can return incorrect answers, and the address shown by `resolvectl` does not tell us what answers the client actually receives.

We therefore checked the system resolver:

```bash
getent ahosts example.org
```

The result was unexpected:

```text
fe80::1%2     STREAM example.org
fe80::1%2     DGRAM
fe80::1%2     RAW

192.168.1.2   STREAM
192.168.1.2   DGRAM
192.168.1.2   RAW
```

Instead of returning public addresses for the requested domain, the system resolver returned the Eltex management address and its link-local IPv6 address.

This was a strong indication that ordinary hostname resolution was being affected by the Eltex or by something in the DNS path.

But we still needed to determine exactly where the unusual answers were coming from.

---

## 6. Capturing DNS Traffic with tcpdump

To understand what was happening, we captured DNS traffic directly on the Wi-Fi interface.

The command was:

```bash
sudo tcpdump -ni wlp0s20f3 -c 12 port 53
```

![Ethernet capture setup](evidence/ethernet-capture-setup-redacted.jpg)

![Captured Ethernet HTTP traffic](evidence/ethernet-http-traffic-capture.jpg)

While the capture was running, we generated DNS requests:

```bash
getent ahosts example.org
```

The earlier capture showed queries to `192.168.1.1` followed by responses containing the local Eltex addresses.

A simplified example from the diagnostic log:

```text
192.168.1.190 > 192.168.1.1.domain:
A? firefox-portal-detection.com

192.168.1.190 > 192.168.1.1.domain:
AAAA? firefox-portal-detection.com

192.168.1.1.domain > 192.168.1.190:
A 192.168.1.2

192.168.1.1.domain > 192.168.1.190:
AAAA fe80::1
```

The same pattern appeared for other domains, including YouTube.

This was particularly important because the captured requests included both record types:

- `A` — IPv4 address lookup.
- `AAAA` — IPv6 address lookup.

The responses pointed to the Eltex rather than to the actual public destinations.

We now had packet-level evidence that the DNS path was returning unexpected local addresses.

However, this capture alone did not conclusively identify which device generated or modified the answers.

---

## 7. Why the Devices Reported "Connected, No Internet"

The Android and Linux connectivity checks helped explain the user-visible symptoms.

Operating systems periodically test Internet availability by requesting known domains and checking the response.

If a connectivity-check domain resolves to the Eltex management address, the device may contact the Eltex web server instead of the intended external service.

We tested the Google connectivity-check address:

```bash
getent ahosts connectivitycheck.gstatic.com
```

Again, the system resolver returned:

```text
fe80::1%2
192.168.1.2
```

Then we tested the HTTP endpoint:

```bash
curl -4 -sI -m 8 \
http://connectivitycheck.gstatic.com/generate_204
```

The response was:

```text
HTTP/1.1 307 Temporary Redirect
Location: http://192.168.1.2/client/wizard.html
Server: lighttpd
```

![Captured HTTP redirect to the Eltex setup wizard](evidence/ethernet-http-redirect-capture.jpg)

![ISP optical connection status](evidence/isp-optical-connection-status.jpg)

This was a major clue.

The request had reached the Eltex web server, which redirected the client to its configuration wizard.

The device was effectively presenting its own setup page instead of allowing the connectivity check to receive the expected response.

This explains why Android could report:

```text
Connected, no internet
```

even though:

- Wi-Fi association worked.
- DHCP worked.
- The gateway responded.
- External IPv4 connectivity was available.

The operating system's connectivity test was not receiving the response it expected.

---

## 8. Testing with Explicit DNS Servers

One possible workaround was to configure public DNS servers directly on the laptop.

We temporarily changed the NetworkManager profile:

```bash
nmcli con mod Elty \
ipv4.dns "1.1.1.1 8.8.8.8" \
ipv4.ignore-auto-dns yes

nmcli con up Elty
```

Then we verified the active DNS configuration:

```bash
resolvectl status wlp0s20f3
```

The output showed:

```text
Current DNS Server: 1.1.1.1
DNS Servers: 1.1.1.1 8.8.8.8
```

However, the system resolver still returned the Eltex addresses:

```bash
getent ahosts example.org
```

This meant that simply changing the DNS servers in the laptop profile did not eliminate the problem.

We then compared the system resolver with explicit DNS queries.

For example:

```bash
dig +short connectivitycheck.gstatic.com @1.1.1.1
```

This returned a normal public IPv4 address:

```text
142.251.150.120
```

Later tests also returned public addresses when querying DNS servers directly:

```bash
dig +short +time=3 +tries=1 example.org @192.168.1.1

dig +short +time=3 +tries=1 example.org @8.8.8.8
```

The results did not match the answers returned by `getent`.

This was a critical distinction.

The problem was not as simple as "the laptop has the wrong DNS server." Different DNS lookup methods were receiving different results.

We therefore avoided assuming that changing the DNS address alone would solve the issue.

---

## 9. Bypassing DNS to Test HTTP Connectivity

We needed one more test to separate DNS resolution from the actual HTTP connection.

The `curl --resolve` option allows a specific IP address to be supplied for a hostname, bypassing the normal DNS lookup.

We used the previously obtained public address:

```bash
curl -4 -sI -m 8 \
--resolve connectivitycheck.gstatic.com:80:142.251.150.120 \
http://connectivitycheck.gstatic.com/generate_204
```

The response was:

```text
HTTP/1.1 204 No Content
Content-Length: 0
```

This was an important result.

The client could successfully reach the external HTTP service when DNS resolution was bypassed.

Combined with the earlier tests, this established that:

- The Wi-Fi bridge was working.
- DHCP was working.
- The default gateway was reachable.
- External IPv4 routing was working.
- The HTTP connectivity-check endpoint was reachable when given the correct destination address.
- Normal hostname resolution remained unreliable.

The problem was therefore concentrated around name resolution and the way the Eltex handled requests for domains.

---

## 10. Configuration Changes and Additional Observations

During the investigation, we also reviewed the Eltex IPv6 and wireless settings.

The following changes were recorded as applied:

| Component | Change |
|---|---|
| Eltex LAN | IPv6 DNS Mode changed to `WANConnection` |
| Eltex RADVD | `AdvOtherConfigFlag` disabled |
| Eltex DHCPv6 | Disabled |
| Eltex | Configuration committed and device rebooted |
| Eltex 2.4 GHz | Channel 11, width 20 MHz |
| Eltex 5 GHz | Channel 48, width 40 MHz |
| Archer 2.4 GHz | Channel 1, width 20 MHz |
| Archer 5 GHz | Channel 36, width 40 MHz |
| Wi-Fi security | WPA2 with AES |
| Eltex services | WPS, UPnP, DLNA and Samba disabled |

The wireless channel changes were made to reduce overlap between the two access points.

The security and service changes were additional configuration cleanup. They were not proven to be the cause of the DNS problem.

The most important point is that these changes did not, by themselves, establish that the DNS issue had been resolved.

After applying the changes, the diagnostic logs still contained examples in which `getent` returned the Eltex addresses.

We therefore kept the investigation open rather than declaring success prematurely.

---

## 11. Findings from Part 3

The investigation eliminated several possible causes.

### Confirmed

- The Eltex was forwarding client traffic to the primary LAN.
- Clients received DHCP configuration from the Archer C6.
- The primary gateway was reachable.
- External IPv4 connectivity worked.
- The Eltex web server redirected the Google connectivity-check request to its own configuration wizard.
- The system resolver returned the Eltex management and link-local addresses for some public hostnames.
- Bypassing DNS with `curl --resolve` allowed the external connectivity-check request to return `204 No Content`.

### Hypotheses that were not confirmed

- The Eltex was necessarily advertising itself as the default IPv6 gateway.
- The X-ray tunnel was responsible for the original DNS problem.
- All DNS requests were being intercepted.
- Changing the DNS servers on the laptop was sufficient to fix the issue.

The packet captures and direct DNS tests showed inconsistent behavior.

One possible explanation was that the device or another component in the network handled different DNS query formats or record types differently. For example, ordinary system resolver requests could behave differently from explicit `dig` queries.

This remained a hypothesis because the final comparison tests had not yet been completed.

---

## 12. Next Part

**Part 4 — DNS Interception: Comparing A and AAAA Queries, EDNS, and the Eltex Setup Wizard**

The next stage will focus on the remaining uncertainty:

- Why did `getent` return local Eltex addresses?
- Why did explicit `dig` queries sometimes return public addresses?
- Did the behavior depend on A versus AAAA records?
- Did EDNS or the DNS query format make a difference?
- Was the DNS response being modified by the Eltex, or somewhere else in the network?

The goal will be to identify the mechanism rather than apply another workaround without understanding the cause.
