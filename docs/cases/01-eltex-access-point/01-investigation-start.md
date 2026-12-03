# Case 01: Repurposing an Eltex NTU-RG-5420G-Wac as a Wi-Fi Access Point

**Series:** Home Network Troubleshooting & Configuration
**Part 1:** Initial Investigation, Network Topology, and First Hypotheses
**Device:** Eltex NTU-RG-5420G-Wac
**Existing Router:** TP-Link Archer C6

---

## 1. Initial Problem

The existing home network was built around a TP-Link Archer C6 router, which provided Internet access, DHCP, and Wi-Fi connectivity.

An additional device, an Eltex NTU-RG-5420G-Wac, was available and intended to be repurposed as an additional Wi-Fi access point connected to the existing network through an Ethernet switch.

![Eltex router front-panel LED status](evidence/router-led-status.jpg)

The objective was not to create a second independent network, but to extend Wi-Fi coverage while preserving the existing network infrastructure.

The requirements were:

- The Archer C6 remains the primary router.
- The Archer C6 continues to provide DHCP services.
- The Eltex operates as a Wi-Fi access point rather than as a separate router.
- Wi-Fi clients connected to the Eltex should belong to the same local network.
- The Eltex management interface should remain accessible from the primary network.
- Connecting the Eltex through a switch should not make its management address inaccessible.

## 2. Target Network Topology

The intended network configuration was:

```mermaid
flowchart TD
    A["Primary Router<br/>TP-Link Archer C6<br/>Gateway · DHCP · Internet"]
    B["Ethernet Switch"]
    C["Eltex NTU-RG-5420G-Wac<br/>Access Point · Wi-Fi"]
    D["Wired Computer"]
    E["Wi-Fi Clients"]

    A -->|LAN| B
    B --> C
    B --> D
    C --> E
```

This was the target topology. At the beginning of the investigation, the Eltex was not yet configured to operate correctly within it.

---

## 3. Why the Eltex Could Not Simply Be Connected as-is

The Eltex had its own network configuration, including WAN, LAN, DHCP, and Wi-Fi settings.

Connecting it to the primary router without first adapting its configuration could lead to several issues:

1. Two DHCP servers operating on the same network could provide conflicting network settings to clients.
2. If the Eltex remained in router mode, it could create an additional subnet.
3. Devices behind the Eltex might become isolated from devices on the primary LAN.
4. Access to the Eltex management interface could be lost after changing the network topology.
5. An IP address conflict could occur if the Eltex management IP matched another device.

The first step was therefore to change the Eltex's role: disable routing functions that were unnecessary for the access-point scenario and ensure that its management interface remained reachable from the primary LAN.

It is important to note that disabling DHCP alone does not necessarily turn a device into a fully functional bridge. Client traffic must also be properly forwarded between Wi-Fi, LAN ports, and the upstream network at Layer 2.

---

## 4. Initial Web Interface Inspection

The initial screenshots showed that the Eltex administrative web interface was accessible.

This was an important starting point: the investigation did not begin by assuming the device was faulty. Instead, we first checked its accessibility and existing configuration.

The investigation identified the following parameters:

| Parameter      | Initial State / Observation                       |
| -------------- | ------------------------------------------------- |
| Device model   | Eltex NTU-RG-5420G-Wac                            |
| Web interface  | Initially accessible                              |
| LAN            | Wired connection was shown as active              |
| WAN            | PPPoE profile with VLAN configuration was present |
| PON            | No signal was reported                            |
| LAN IP         | Initially configured in a separate subnet         |
| DHCP           | Enabled                                           |
| Wi-Fi          | Settings for two frequency bands were available   |
| Operating mode | Required adaptation to the access-point role      |

![Eltex device information](evidence/eltex-device-information-redacted.jpg)

![Eltex firmware and system information](evidence/eltex-firmware-and-system-information.jpg)

At this stage, it was important to distinguish between the settings that needed to be changed and those that should preferably remain untouched.

---

## 5. WAN and PON Were Not the Primary Focus

The Eltex was originally designed for use in network configurations that included GPON connectivity. Its configuration therefore contained WAN and PON parameters.

However, Internet access was already provided by the Archer C6 in our scenario.

There was no need to configure the Eltex as a second Internet gateway or modify the existing WAN/PPPoE configuration.

![Eltex WAN configuration](evidence/eltex-wan-configuration-redacted.jpg)

**Investigation principle:** If a part of the system is already working and is not directly related to the problem being investigated, avoid changing it without a clear reason.

Reducing the number of variables changed at the same time makes it easier to identify the actual cause of a problem.

The PON status reported as `No signal` was not, by itself, evidence of a Wi-Fi or LAN malfunction in this scenario.

This does not mean that such a status is universally normal for every operating mode or device configuration. It was evaluated in the context of the specific task.

---

## 6. Choosing a Management IP Address

Initially, the Eltex and the primary router were configured to use different IP address ranges.

This was convenient for initial access to the Eltex interface, but not ideal for the final network topology.

Once the access point was connected to the primary network, its management address needed to be located within the same subnet as the primary router.

The selected management address was:

```text
192.168.1.2
```

Subnet mask:

```text
255.255.255.0
```

The primary router was operating within:

```text
192.168.1.0/24
```

The Eltex management address therefore needed to belong to the primary subnet without conflicting with the Archer C6 or any other device.

### Why a Static IP Was Chosen

A permanent management address is more convenient for an access point:

- The address does not change after a reboot.
- The management interface remains accessible at a predictable address.
- Troubleshooting becomes easier.
- There is no need to search for the device in the DHCP client list every time.
- The management interface can be accessed without relying on the Eltex obtaining a DHCP lease.

The address should be selected outside the DHCP allocation pool or reserved in the primary router to avoid address conflicts.

During the investigation, the DHCP range of the primary router was checked, and the selected address did not overlap with it.

> **Technical note:** Choosing an address outside the DHCP pool does not guarantee that the address is unused. Another device may have a manually configured address in the same range. Checking the DHCP client list and reservations is useful, but a conflict check is also recommended.

---

## 7. Pre-Configuration Checklist

Before applying changes, we established a safe transition plan:

1. Check whether the selected management IP address is already in use.
2. Change the Eltex LAN address.
3. Disable the Eltex DHCP server.
4. Save the configuration and verify that the changes were applied.
5. Connect the Eltex to the primary network through the switch.
6. Verify accessibility at the new IP address.
7. Confirm that Wi-Fi clients receive their IP addresses from the Archer C6.

At this point, we did not yet know how smoothly the configuration change would work.

This would later become one of the main troubleshooting challenges.

---

## 8. Findings from the Initial Investigation

The initial investigation identified the required architectural change rather than an actual hardware failure.

We established that:

- The Eltex was accessible through its administrative interface.
- The device had its own network configuration.
- The primary Internet gateway did not need to be changed.
- The Eltex needed to be adapted to the access-point scenario.
- A permanent management IP was required within the primary network.
- DHCP should remain enabled on the Archer C6, not on the Eltex.
- WAN and PON were not the primary focus of this investigation.

The problem was not solved yet.

Instead, we established a technically justified plan and eliminated several unnecessary configuration changes.

This distinction is important when reconstructing the investigation: the solution did not appear immediately. First, we defined the target architecture, then proceeded to modify settings and verify the actual results.

---

## 9. Next Part

**Part 2 — Reconfiguring the Eltex: DHCP, Management IP, Wi-Fi, and Web Interface Issues**

The next part will cover the actual configuration changes, disabling DHCP, changing the IP address, configuring Wi-Fi, and investigating why the web interface initially appeared not to apply the changes correctly.
