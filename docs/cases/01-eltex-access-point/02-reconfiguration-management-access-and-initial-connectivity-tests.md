# Case 01: Repurposing an Eltex NTU-RG-5420G-Wac as a Wi-Fi Access Point

**Series:** Home Network Troubleshooting & Configuration  
**Part 2:** Reconfiguration, Management Access, and Initial Connectivity Tests  
**Device:** Eltex NTU-RG-5420G-Wac  
**Primary Router:** TP-Link Archer C6

---

## 1. Applying the New Network Configuration

After the initial investigation, we had a clear target configuration:

- Archer C6 remains the primary router and DHCP server.
- Eltex should operate as a Wi-Fi access point connected to the existing LAN.
- Eltex management interface should have a static address within the primary subnet.
- DHCP on Eltex should be disabled.
- WAN and GPON settings should remain untouched.

The primary network was:

```text
192.168.1.0/24
```

The management address selected for Eltex was:

```text
192.168.1.2
```

The Archer C6 address was:

```text
192.168.1.1
```

The DHCP pool on Archer was:

```text
192.168.1.100 – 192.168.1.249
```

![Archer DHCP reservations](evidence/archer-dhcp-reservations-redacted.jpg)

This meant the Eltex management address was outside the DHCP pool.

## 2. Changing the LAN Settings

The Eltex LAN configuration was adjusted to the following values:

| Parameter | Value |
|---|---|
| IP Address | `192.168.1.2` |
| Subnet Mask | `255.255.255.0` |
| DHCP Mode | `None` |
| Firewall | Disabled |
| Blocking | Disabled |
| IGMP Snooping | Enabled |

![Eltex LAN interface settings](evidence/eltex-lan-interface-settings.jpg)

![Eltex LAN security and IGMP settings](evidence/eltex-lan-security-and-igmp-settings.jpg)

The DHCP server was disabled because DHCP allocation was already handled by Archer.

The management IP was changed to make the device accessible from the same local network as the primary router.

An important detail: disabling DHCP does not automatically guarantee that an access point works as a bridge. Wi-Fi clients and Ethernet ports must still be connected to the same Layer 2 network.

At this stage, we still needed to verify that the Eltex actually forwarded client traffic correctly.

---

## 3. The Management Interface Disappeared

After applying the new IP address, the old management address was no longer accessible:

```text
192.168.0.1
```

This was expected if the configuration had been successfully applied.

However, the new address initially appeared unreachable as well:

![Firefox management interface connectivity error](evidence/firefox-management-interface-connectivity-error.jpg)

```text
192.168.1.2
```

The first problem was not necessarily the Eltex itself.

The laptop was still configured with an Ethernet address from the previous subnet:

```text
192.168.0.10/24
```

A device configured in `192.168.0.0/24` cannot directly communicate with `192.168.1.2` without appropriate routing.

The laptop's network configuration therefore had to be changed to match the new subnet.

---

## 4. Establishing a Temporary Static Connection

To troubleshoot the device directly, we temporarily disconnected the laptop's Wi-Fi and configured its Ethernet interface manually.

The interface name in our Linux environment was:

```text
enp2s0f0
```

Commands used:

```bash
nmcli radio wifi off

sudo ip addr flush dev enp2s0f0

sudo ip addr add 192.168.1.10/24 dev enp2s0f0

ping -c 3 192.168.1.2
```

![Linux IP addresses and gateway test](evidence/linux-ip-addresses-and-gateway-test.jpg)

This removed the previous Ethernet IP configuration and assigned a temporary address in the new subnet.

The purpose was to eliminate routing ambiguity and test the Eltex directly.

If the management interface was still inaccessible, the alternative was to return the laptop to the original subnet and test whether the device had retained its original address.

This approach allowed us to distinguish between:

- configuration changes that had been successfully applied;
- changes that had not been saved;
- and simple connectivity problems caused by the laptop's own IP configuration.

---

## 5. Verifying the Physical Link

During the troubleshooting process, we also checked the Ethernet interface status.

```bash
ip -br link show enp2s0f0
```

And, where available:

```bash
sudo ethtool enp2s0f0 | grep -E "Speed|Duplex|Link detected"
```

![Eltex LAN port status](evidence/eltex-lan-port-status.jpg)

![Wired access and management tests](evidence/wired-access-and-management-tests.txt)

These checks were useful because an active network profile does not necessarily mean that the remote device is responding.

NetworkManager can report an active connection even when the destination is unavailable.

We needed to distinguish the following layers:

1. Ethernet link established.
2. Laptop has a correctly configured IP address.
3. Eltex responds at the expected address.
4. Web management interface accepts connections.
5. Wi-Fi clients can communicate through the Eltex.

Each layer had to be verified separately.

---

## 6. Connecting the Eltex to the Existing Network

Once the Eltex configuration had been applied, the intended physical topology was restored:

```mermaid
flowchart TD
    A["TP-Link Archer C6<br/>192.168.1.1<br/>DHCP Server"]
    B["Ethernet Switch"]
    C["Eltex<br/>192.168.1.2<br/>DHCP Disabled"]
    D["Wired PC"]
    E["Wi-Fi Client"]

    A --> B
    B --> C
    B --> D
    C --> E
```

Only one Ethernet connection was used between the Eltex and the switch.

Connecting multiple LAN cables between the same devices without a correctly configured link aggregation mechanism could create a network loop.

The Eltex was connected through a LAN port, not through the PON port.

---

## 7. Verifying the Management Address

After reconnecting the Eltex to the existing network, we checked whether the new management IP was reachable.

The laptop was connected to the Archer network, and the following test was performed:

```bash
ping -c 3 192.168.1.2
```

The device was subsequently confirmed to respond at the selected management address.

![LAN scan and Eltex ping test](evidence/lan-scan-and-eltex-ping.jpg)

The MAC address visible in the neighbor table matched the Eltex device.

This was a significant milestone:

- The management IP had been changed successfully.
- DHCP was disabled on Eltex.
- The device was reachable through the switch.
- The existing Archer network remained operational.

The Eltex did not necessarily appear in Archer's DHCP client list because it used a statically configured IP address and therefore did not request a DHCP lease.

This absence was not evidence of a failure.

---

## 8. Testing Wi-Fi Client Connectivity

The next step was to test the access point from a client device.

The phone was connected to the Eltex Wi-Fi network.

The expected configuration was:

| Parameter | Expected |
|---|---|
| Client IP | `192.168.1.x` |
| Gateway | `192.168.1.1` |
| DHCP server | Archer C6 |
| Local network | Same as primary LAN |

![Android Wi-Fi connection details](evidence/android-wifi-connection-details.jpg)

The client should receive its configuration from the Archer C6 through the Eltex.

At this point, the test was no longer about whether the Eltex management interface worked. It was about whether the Wi-Fi network properly forwarded traffic to the primary router.

The laptop and phone were able to obtain addresses from the primary network, and communication with the Archer gateway was confirmed.

![Archer DHCP client list](evidence/archer-dhcp-client-list-redacted.jpg)

![Archer connected devices](evidence/archer-connected-devices-redacted.jpg)

This demonstrated that the basic bridging and DHCP path was functioning.

---

## 9. The Unexpected Result: Connected, but No Internet

Despite successful local connectivity, the phone and laptop reported that the Wi-Fi network had no Internet access.

The situation was confusing:

- The Eltex management interface was accessible.
- The client received an IP address from the Archer.
- The gateway was reachable.
- The local network was functioning.
- Internet connectivity checks still failed.

This suggested that the problem was no longer related to the Eltex management IP or the basic LAN bridge.

The next stage of the investigation therefore shifted from configuration to traffic analysis.

We needed to determine whether the problem was caused by:

- IPv6 configuration;
- DNS resolution;
- traffic filtering;
- or unexpected behavior of the Eltex when operating without an active GPON connection.

---

## 10. Results of Part 2

The reconfiguration achieved several important objectives:

- Eltex management address changed to `192.168.1.2`.
- DHCP was disabled on the Eltex.
- Archer C6 remained the DHCP server.
- The Eltex was connected to the existing LAN through the switch.
- Management access was restored.
- Wi-Fi clients received addresses from the primary network.
- Local communication with the primary gateway was verified.

However, the access point was not yet fully operational from the user's perspective because Internet access for clients connected through Eltex remained unreliable.

The configuration was partially successful, and the remaining problem required a different troubleshooting approach.

---

## Next Part

**Part 3 — Connected, but No Internet: Investigating IPv6, DNS, and Traffic Forwarding**

We will examine the diagnostic commands, packet captures, DNS tests, and the hypotheses that initially appeared plausible but were later disproved.
