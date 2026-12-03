# Case 01: Repurposing an Eltex NTU-RG-5420G-Wac as a Wi-Fi Access Point

**Series:** Home Network Troubleshooting & Configuration

**Part 4:** DNS Interception: Comparing A and AAAA Queries, EDNS, and the Eltex Setup Wizard

**Device:** Eltex NTU-RG-5420G-Wac

**Primary Router:** TP-Link Archer C6

---

## 1. The Remaining Mystery

In the previous part, we established that the basic network infrastructure was functioning:

- Wi-Fi association worked.
- DHCP requests reached the Archer C6.
- Clients could communicate with the primary gateway.
- External IPv4 connectivity was available.
- HTTP connectivity checks succeeded when DNS resolution was bypassed.
- Normal hostname resolution could return the Eltex management address instead of a public IP address.

The problem was therefore more specific than a general Internet connectivity failure.

The most confusing observation was that different DNS tools appeared to receive different answers for the same domain.

For example, the system resolver:

```bash
getent ahosts example.org
```

returned local addresses associated with the Eltex:

```text
fe80::1%2
192.168.1.2
```

However, explicit DNS queries using `dig` sometimes returned normal public IP addresses.

This raised a new question:

> Why would the same domain resolve differently depending on the tool used to perform the lookup?

Rather than immediately changing the router or resetting the Eltex, we decided to compare the actual DNS requests and responses.

---

## 2. Confirming That the DNS Path Was Unusual

The laptop was configured to use the Archer C6 as its DNS server.

The active DNS configuration was checked with:

```bash
resolvectl status wlp0s20f3
```

The relevant output showed:

```text
Current DNS Server: 192.168.1.1
DNS Servers: 192.168.1.1
Default Route: yes
```

At first glance, this appeared correct. The laptop was sending DNS requests to the primary router.

However, the results returned by the system resolver did not correspond to the expected public addresses.

We captured DNS traffic on the Wi-Fi interface:

```bash
sudo tcpdump -ni wlp0s20f3 -c 12 port 53
```

While the capture was running, we generated hostname lookups:

```bash
getent ahosts example.org
```

The captured traffic contained queries sent to the Archer C6, followed by responses containing the Eltex addresses.

A simplified example from the investigation:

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

The important observation was that both IPv4 and IPv6 DNS queries were present.

The DNS response contained:

| Record type | Returned address | Expected behavior                              |
| ----------- | ---------------- | ---------------------------------------------- |
| A           | `192.168.1.2`    | A public IPv4 address for the requested domain |
| AAAA        | `fe80::1`        | A public IPv6 address, if available            |

![Public DNS and hostname resolution tests](evidence/public-dns-and-hostname-resolution-tests.jpg)

These answers pointed to the Eltex rather than to the requested public destination.

However, there was still an important limitation: the capture showed the response arriving from the address of the Archer C6. It did not, by itself, conclusively establish which physical device had generated or modified the response.

We therefore continued the investigation rather than treating the packet capture as proof of the exact interception mechanism.

---

## 3. Testing Different DNS Servers

One possible explanation was that the Archer C6 was returning incorrect DNS answers.

To test this, we temporarily configured public DNS servers on the Linux laptop.

```bash
nmcli con mod Elty \
ipv4.dns "1.1.1.1 8.8.8.8" \
ipv4.ignore-auto-dns yes

nmcli con up Elty
```

The active DNS configuration was checked again:

```bash
resolvectl status wlp0s20f3
```

The result showed:

```text
Current DNS Server: 1.1.1.1
DNS Servers: 1.1.1.1 8.8.8.8
```

[View the public DNS server interception tests](evidence/dns-public-server-interception-tests.txt)

This confirmed that the laptop had been configured to use the new DNS servers.

We then repeated the system resolver test:

```bash
getent ahosts example.org
```

The unexpected local addresses still appeared.

This was an important result.

Changing the DNS server configuration on the laptop did not eliminate the problem.

At this point, the explanation that the Archer C6 simply had an incorrect DNS configuration was insufficient.

---

## 4. Comparing `getent` and `dig`

The next step was to compare the system resolver with direct DNS queries.

The system resolver uses the operating system's configured name-resolution mechanisms. `dig`, on the other hand, allows us to construct DNS queries and direct them to a specific server.

We tested the connectivity-check domain against Cloudflare DNS:

```bash
dig +short connectivitycheck.gstatic.com @1.1.1.1
```

The result was a public IPv4 address:

```text
142.251.150.120
```

We then tested `example.org` against the configured local DNS server and Google Public DNS:

```bash
dig +short +time=3 +tries=1 example.org @192.168.1.1
```

```bash
dig +short +time=3 +tries=1 example.org @8.8.8.8
```

These direct queries returned legitimate public addresses during the tests.

This created an apparent contradiction:

| Test                        | Observed result                     |
| --------------------------- | ----------------------------------- |
| `getent ahosts example.org` | Eltex local addresses               |
| `dig` against `192.168.1.1` | Public addresses                    |
| `dig` against `8.8.8.8`     | Public addresses                    |
| `dig` against `1.1.1.1`     | Public address in the observed test |

[View the explicit public DNS resolver test](evidence/dns-explicit-public-resolver-test.txt)

The issue was not simply that all DNS queries were being redirected to the Eltex.

Some queries appeared to work normally, while others produced local addresses.

We needed to understand what distinguished them.

---

## 5. A False Lead: Changing the DNS Server to Cloudflare

The public DNS configuration initially looked like a possible workaround.

However, the subsequent packet timing and responses complicated this assumption.

A query directed to `1.1.1.1` returned the Eltex addresses in one of the recorded tests. The response arrived in approximately 2.7 ms.

For comparison, a previous test to the actual external address `1.1.1.1` had shown a latency of approximately 82 ms.

This was suspicious.

A DNS response arriving in a few milliseconds with the same local addresses suggested that the response might not have come from the intended external DNS server.

The result was consistent with local interception or response modification, but the exact mechanism had not yet been conclusively identified.

This was an important correction to our earlier assumption:

> Specifying a public DNS server does not necessarily guarantee that the DNS request reaches that server unchanged.

The DNS server address in the command is the intended destination. Packet-level evidence is needed to determine what actually happens to the request and response.

---

## 6. Investigating the DNS Record Types: A and AAAA

The DNS captures contained pairs of requests:

```text
A? example.org
AAAA? example.org
```

These requests ask for different types of information.

| DNS record | Purpose      |
| ---------- | ------------ |
| A          | IPv4 address |
| AAAA       | IPv6 address |

The Eltex returned:

```text
A     192.168.1.2
AAAA  fe80::1
```

The returned addresses corresponded to the device's local interfaces.

This raised the possibility that the behavior was related to IPv6.

One earlier experiment had involved disabling IPv6 on the laptop's network connection:

```bash
nmcli con mod Elty ipv6.method disabled
nmcli con up Elty
```

With IPv6 disabled, Internet access had previously appeared to work.

This was an important clue, but it was not enough to conclude that IPv6 itself was the root cause.

Disabling IPv6 changes more than one aspect of the client's behavior. It can prevent the system from requesting AAAA records, change address-selection behavior, and alter which network configuration mechanisms are used.

The observed improvement was therefore compatible with several explanations.

One possibility was that the Eltex reacted specifically to AAAA queries.

Another possibility was that the problem affected a different characteristic of the DNS request, and disabling IPv6 merely changed the requests being generated.

We needed to distinguish these possibilities experimentally.

---

## 7. The EDNS Hypothesis

The next hypothesis concerned EDNS.

EDNS (Extension Mechanisms for DNS) allows DNS clients to extend the original DNS protocol, including advertising a larger UDP response size and supporting additional capabilities.

The investigation suggested that `dig` and the ordinary system resolver might be generating different DNS packets.

A standard `dig` query generally includes EDNS information unless it is explicitly disabled.

The captured ordinary DNS queries appeared to be simple requests, approximately 46 bytes long, and were generated in pairs for A and AAAA records.

This suggested a possible explanation:

- DNS requests containing EDNS might pass through normally.
- Simpler DNS requests might trigger the Eltex behavior.
- Alternatively, the interception might be associated specifically with AAAA requests.

These were hypotheses, not established findings.

To distinguish them, we planned a controlled comparison.

### Test 1 — IPv4 lookup through the system resolver

```bash
getent ahostsv4 example.org
```

This test was intended to determine whether the system resolver's IPv4-only lookup returned a normal public address.

### Test 2 — DNS query with EDNS

```bash
dig +time=3 +tries=1 example.org @1.1.1.1
```

This would provide a baseline query using the normal `dig` behavior.

### Test 3 — DNS query without EDNS

```bash
dig +noedns +time=3 +tries=1 example.org @1.1.1.1
```

This would allow us to compare the result with the normal EDNS-enabled query.

### Test 4 — AAAA query without EDNS

```bash
dig +noedns +time=3 +tries=1 AAAA example.org @1.1.1.1
```

This would test whether the behavior was specifically associated with IPv6 DNS requests.

The planned interpretation was:

| Result                                                                                    | Possible interpretation                                      |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `getent ahostsv4` returns a public address, while `dig +noedns` returns the Eltex address | The behavior may depend on EDNS or the DNS query format      |
| A queries work, but AAAA queries return the Eltex address                                 | The behavior may be associated with AAAA requests            |
| Both A and AAAA queries are affected                                                      | The behavior may not be limited to IPv6 record requests      |
| All tests return public addresses                                                         | The issue may be intermittent or dependent on another factor |

The comparison needed to be performed while capturing packets so that we could correlate the actual requests and responses.

**The archive contains the proposed tests, but not their final results. We cannot yet select one of these explanations as confirmed.**

---

## 8. The Eltex Setup Wizard: A Major Clue

DNS was not the only part of the investigation that produced unexpected behavior.

We also examined the HTTP connectivity-check request.

The command was:

```bash
curl -4 -sI -m 8 \
http://connectivitycheck.gstatic.com/generate_204
```

Instead of the expected HTTP `204 No Content` response, we received:

```text
HTTP/1.1 307 Temporary Redirect
Location: http://192.168.1.2/client/wizard.html
Server: lighttpd
```

[View the DNS resolution and setup wizard redirect log](evidence/dns-resolution-and-wizard-redirect.txt)

[View the connectivity-check redirect log](evidence/connectivity-check-redirect.txt)

The request had reached the Eltex web server.

The device redirected the client to its configuration wizard:

```text
/client/wizard.html
```

This explained why the phone could report:

> Connected, no internet

The operating system was attempting to verify Internet connectivity by contacting a known external endpoint.

Instead, it was being redirected to the Eltex setup interface.

The device was effectively presenting its own configuration page rather than allowing the connectivity-check request to complete as expected.

The investigation also included a screenshot of the phone displaying a Rostelecom page indicating that the optical connection was unavailable.

This was consistent with the Eltex setup wizard being presented to the client.

The important distinction was that this HTTP redirect was directly observed. It was not merely a hypothesis.

---

## 9. Bypassing DNS to Isolate the HTTP Layer

To determine whether HTTP itself was being intercepted, we bypassed DNS resolution using `curl --resolve`.

The command supplied a known public IP address for the requested hostname:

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

This was a significant result.

The client could successfully reach the external connectivity-check endpoint when the hostname was resolved to the correct public address.

It established that the HTTP connectivity-check request itself could succeed when DNS resolution was bypassed.

Together with the previous tests, the evidence pointed toward a problem involving name resolution rather than a general failure of Internet routing.

However, it did not prove that every HTTP request was unaffected or that every DNS request was intercepted.

---

## 10. Checking Whether the Eltex Was the Intercepting Device

One of the remaining questions was whether the Eltex itself generated the DNS responses.

The packet capture showed DNS responses arriving from the Archer C6 address:

```text
192.168.1.1
```

But the response contents pointed to the Eltex:

```text
192.168.1.2
fe80::1
```

We considered checking the Ethernet source MAC address of the DNS response.

The proposed capture was:

```bash
sudo tcpdump -ni wlp0s20f3 -e -c 4 udp port 53
```

[View the DNS system resolver packet capture](evidence/dns-system-resolver-capture.txt)

The `-e` option displays Ethernet-level information, including MAC addresses.

This could help identify which device was transmitting the DNS response onto the local network.

However, the original investigation contained uncertainty about the interpretation of the observed MAC address.

A response carrying the Eltex addresses does not automatically prove that the Eltex generated it. The response could potentially be modified, forwarded, or generated by another network component.

The source MAC would provide another piece of evidence, but it would need to be compared with the verified MAC addresses of the Archer and Eltex.

We did not treat this point as conclusively resolved.

---

## 11. Additional Tests That Were Proposed but Not Completed

The investigation reached the point where several targeted tests were proposed.

### Test the DNS behavior using an unused local address

The proposed command was:

```bash
dig +short +time=3 +tries=1 example.org @192.168.1.254
```

The address was believed to be unused.

The purpose was to determine whether DNS requests sent to an arbitrary local destination were also intercepted.

If the request returned the Eltex address despite the destination not being an active DNS server, this would provide evidence of broader local DNS interception.

However, this test was not completed in the archived investigation.

### Inspect the Eltex DNS configuration

We planned to inspect:

- Services → DNS
- Services → Firewall
  - Parental Control
  - URL Blocking
  - Domain Blocking
- Services → DHCP
- Advance → Others

The purpose was to look for configuration options that could explain DNS behavior or the presentation of the setup wizard.

The relevant screenshots and final configuration analysis were not present in the archive.

### Investigate the WAN configuration

Another proposed experiment was to temporarily disable the WAN connection:

```text
WAN → ppp0_nas0_0 → Admin Status = Disable
```

The hypothesis was that the Eltex might present its setup wizard or modify DNS responses because its WAN connection was unavailable.

This was only a proposed experiment.

It was not performed, and we deliberately did not disable the WAN configuration as part of this investigation.

---

## 12. What We Confirmed

By the end of the available investigation, the following findings were supported by evidence:

- The Eltex was forwarding traffic between Wi-Fi clients and the primary LAN.
- DHCP was functioning through the Archer C6.
- The primary gateway was reachable.
- External IPv4 connectivity worked.
- Normal hostname resolution could return local Eltex addresses.
- DNS behavior differed between the system resolver and some explicit `dig` queries.
- Changing the laptop's DNS configuration to public servers did not consistently eliminate the unusual responses.
- The Eltex web server redirected the Google connectivity-check request to its own setup wizard.
- Bypassing DNS with `curl --resolve` allowed the connectivity-check endpoint to return `204 No Content`.

These findings significantly narrowed the problem.

## 13. What Remained Unproven

The following questions remained open:

- Was DNS interception performed directly by the Eltex?
- Was the Archer C6 involved in forwarding or modifying the DNS responses?
- Did the behavior depend on A versus AAAA queries?
- Did EDNS change the behavior?
- Were only certain domains affected?
- Was the setup wizard being presented because the WAN connection was unavailable?
- Would inspecting or changing the Eltex DNS configuration resolve the problem?
- Would disabling the WAN interface change the observed behavior?

The available evidence did not establish a single definitive root cause.

---

## 14. Lessons from the Investigation

This stage of the troubleshooting process demonstrated several important principles.

### Do not assume that a DNS server address guarantees the destination of a query

A command specifying `@1.1.1.1` tells the DNS client where it intends to send a request.

It does not, by itself, prove that the request reaches that server or that the response comes from it.

Packet captures and timing comparisons can reveal unexpected behavior.

### Compare different DNS clients

`getent`, browser resolution, NetworkManager connectivity checks, and `dig` do not necessarily generate identical DNS requests.

Testing only one client can hide important differences.

### A and AAAA queries must be considered separately

IPv4 and IPv6 DNS records are different query types.

If a device behaves differently when IPv6 is enabled, the reason may involve AAAA requests, address-selection behavior, IPv6 configuration, or another related mechanism.

Disabling IPv6 may be a useful diagnostic workaround, but it does not automatically establish the root cause.

### Separate DNS from HTTP

The `curl --resolve` test was particularly useful because it allowed the HTTP request to be tested without relying on DNS.

This helped distinguish the name-resolution problem from the underlying external connection.

### Do not declare a root cause before completing the experiment

We had several plausible explanations.

The correct next step was not to choose the most convincing one prematurely, but to perform controlled comparisons and gather the missing evidence.

---

## 15. Conclusion

The Eltex access-point configuration had progressed beyond the initial networking problem.

The device was connected to the existing LAN, clients received DHCP configuration from the Archer C6, and external IPv4 connectivity was available.

However, normal hostname resolution was producing unexpected local addresses, and the Eltex setup wizard was intercepting the HTTP connectivity-check request.

The DNS investigation suggested that the behavior might depend on the DNS query format, the requested record type, or a local interception mechanism.

The EDNS and A/AAAA comparison tests were the next logical step, but their results were not available in the original archive.

Therefore, the final root cause remained unconfirmed.

The investigation was left open at this point rather than being presented as a solved problem.

---

## 16. Next Part

Part 5 - Wi-Fi Optimization and Security Hardening


