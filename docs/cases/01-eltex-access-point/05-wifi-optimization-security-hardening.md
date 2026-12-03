# Case 01: Repurposing an Eltex NTU-RG-5420G-Wac as a Wi-Fi Access Point

**Series:** Home Network Troubleshooting & Configuration  
**Part 5:** Wi-Fi Optimization and Security Hardening  
**Device:** Eltex NTU-RG-5420G-Wac  
**Primary Router:** TP-Link Archer C6

---

## 1. From Connectivity Troubleshooting to Configuration Optimization

The previous parts of this investigation focused on getting the Eltex NTU-RG-5420G-Wac connected to an existing home network and diagnosing the problems that prevented clients from accessing the Internet normally.

By this stage, the network architecture had been established:

- TP-Link Archer C6 remained the primary router.
- DHCP was provided by the Archer.
- The Eltex was connected to the existing LAN.
- The Eltex management interface was accessible.
- Wi-Fi clients could connect to the Eltex.
- The investigation had identified unexpected DNS responses and redirection to the Eltex setup wizard.

However, simply making the network operational was not the end of the project.

The Eltex had originally been designed as a multifunctional GPON terminal/router. When repurposed as a Wi-Fi access point, some of its wireless settings required optimization, while several services that were unnecessary for the new role could be disabled.

This part documents the wireless configuration changes and security hardening performed during the investigation.

---

## 2. Wireless Channel Planning

The Eltex and Archer C6 were operating in the same physical environment.

Both devices provided Wi-Fi in the 2.4 GHz and 5 GHz bands. If their channel assignments overlapped excessively, the two access points could compete for airtime and reduce the efficiency of the wireless network.

The goal was not to eliminate all radio interference—neighboring networks were also present—but to reduce avoidable interference between our own access points.

### 2.1 The 2.4 GHz Band

The 2.4 GHz band has relatively few non-overlapping channels.

In the commonly used channel plan, channels 1, 6, and 11 are the usual choices for a 20 MHz channel width.

Using channels that are too close together can result in overlapping channel footprints.

During the investigation, the Eltex was observed using channel 7 with a 40 MHz width. The Archer was also using automatic channel selection, and its observed channel varied during testing.

![2.4 GHz Wi-Fi channel scan](evidence/wifi-scan-2ghz-redacted.jpg)

The result was undesirable because the two access points could overlap in the 2.4 GHz band.

We therefore changed the configuration to use fixed channels and a narrower channel width.

### Final 2.4 GHz configuration

| Device | Channel | Width |
|---|---:|---:|
| Archer C6 | 1 | 20 MHz |
| Eltex NTU-RG-5420G-Wac | 11 | 20 MHz |

The channel separation was intended to reduce interference between the two access points.

The 20 MHz width was selected because the 2.4 GHz band is relatively crowded. Using 40 MHz would consume a larger portion of the available spectrum and increase the likelihood of overlapping neighboring networks.

### Why not leave everything on Auto?

Automatic channel selection is useful, especially when the surrounding radio environment changes.

However, two nearby access points independently selecting channels do not necessarily coordinate with one another.

An access point may select a channel that is acceptable from its own perspective but overlaps with the other access point.

For this particular network, manually assigning channels provided more predictable behavior.

---

## 3. Optimizing the 5 GHz Band

The 5 GHz band offered more available channels and generally provided more flexibility for channel planning.

During the investigation, the Eltex was observed using channel 52 with automatic DFS selection.

DFS (Dynamic Frequency Selection) allows Wi-Fi equipment to use certain frequencies shared with radar systems. If radar activity is detected, the access point may have to change channels or temporarily stop transmitting on the affected frequency.

This can create additional complications:

- Some client devices do not support all DFS channels.
- An access point may change channels after detecting radar.
- The network may temporarily become unavailable during a channel change.
- Troubleshooting becomes more difficult when the channel changes automatically.

For this configuration, we selected channels in the lower 5 GHz range to avoid the DFS behavior observed during the investigation.

### Final 5 GHz configuration

| Device | Channel | Width |
|---|---:|---:|
| Archer C6 | 36 | 40 MHz |
| Eltex NTU-RG-5420G-Wac | 48 | 40 MHz |

The two access points were configured with different channel blocks.

The purpose was to reduce unnecessary overlap between them while keeping the configuration predictable.

### Why 40 MHz instead of 80 MHz?

An 80 MHz channel provides a wider channel and can potentially support higher data rates under suitable conditions.

However, wider channels consume more spectrum.

In a home environment with multiple access points and neighboring Wi-Fi networks, wider channels may increase the probability of overlap and reduce the number of independently usable channel blocks.

We therefore selected 40 MHz as a compromise between performance and coexistence.

The goal was a stable wireless network rather than maximizing the theoretical PHY rate.

---

## 4. Separating the Wireless Bands

The Archer C6 had Smart Connect enabled previously, which combined the 2.4 GHz and 5 GHz networks under a unified configuration.

This feature can simplify client connections by allowing the router to influence which band a device uses.

However, it also makes troubleshooting more complicated because the client may move between bands automatically.

During the investigation, Smart Connect was disabled on the Archer so that the 2.4 GHz and 5 GHz configurations could be managed independently.

This made it easier to:

- Select specific channels.
- Set different channel widths.
- Verify which band a client was connected to.
- Diagnose connectivity problems.
- Compare wireless behavior between access points.

Band Steering on the Eltex was also left disabled.

At this stage, there was no need to introduce additional automatic behavior while the network was still being investigated.

A simpler configuration made the results easier to interpret.

---

## 5. Wireless Security: WPA2 and AES

The wireless security configuration was another area that required attention.

During the investigation, the Eltex was configured with a mixed WPA/WPA2 mode.

Mixed modes can provide compatibility with older clients, but depending on the configuration, they may permit weaker encryption options.

The recommended configuration for this network was:

- WPA2-Personal (WPA2-PSK).
- AES encryption.
- Avoid TKIP.
- Disable WPA3 if it caused compatibility issues with the existing clients.
- Use a strong, unique Wi-Fi password.

The final configuration was recorded as WPA2/AES.

### Why AES?

AES is the preferred encryption method for WPA2.

TKIP is an older mechanism retained primarily for legacy compatibility. It should not be used when modern clients can operate with AES.

The objective was to maintain compatibility with the phones and laptops already connected to the network without unnecessarily enabling legacy security options.

### Password considerations

The Wi-Fi password should be:

- Unique to this network.
- Long enough to resist guessing.
- Not reused for the router administration account.
- Not included in screenshots or public documentation.

The original device label contained default credentials and other identifying information. These were not reproduced in this article.

---

## 6. WPS: Disabled

WPS (Wi-Fi Protected Setup) is designed to simplify the process of connecting wireless clients.

However, it was unnecessary for this access-point configuration.

The Eltex was already configured with a Wi-Fi password, and clients could connect using the normal authentication process.

WPS was therefore disabled.

This reduced the number of enabled wireless onboarding mechanisms and removed a feature that was not required for the intended role of the device.

---

## 7. Disabling Unnecessary Services

The Eltex was originally a multifunctional network terminal.

After repurposing it as a Wi-Fi access point, several services were no longer needed.

The following services were disabled.

### 7.1 UPnP

UPnP can allow devices on a network to request automatic port mappings on a router.

This functionality is useful in some home-router scenarios, but the Eltex was no longer supposed to act as the primary Internet gateway.

Port forwarding and Internet routing were handled by the Archer C6.

UPnP was therefore disabled on the Eltex.

### 7.2 DLNA

DLNA provides media-discovery and sharing functionality between compatible devices.

It was not needed for the Eltex to provide Wi-Fi connectivity.

The media-server functionality was disabled.

### 7.3 Samba

Samba provides SMB-based file sharing.

During the investigation, Samba was found to be enabled with a guest-access configuration.

The archived investigation identified the guest credentials as:

```text
guest / guest
```

This was an unnecessary file-sharing service on a device whose primary purpose was now wireless access.

Samba was disabled.

The change removed an additional service that did not contribute to the intended network architecture.

### Why disable services instead of leaving them enabled?

A multifunctional device may provide many services by default.

When its role changes, those services may no longer be necessary.

Leaving unused services enabled increases the number of components that must be maintained and potentially exposed to clients on the local network.

The principle applied here was simple:

> Configure the device for the role it actually performs, and disable functionality that is no longer required.

---

## 8. DHCP and the Access-Point Role

The Eltex was not intended to provide IP addresses to clients.

The Archer C6 remained the central DHCP server.

The Eltex DHCP configuration was therefore disabled.

The intended network architecture was:

```text
                    Internet
                       |
                TP-Link Archer C6
               Router / DHCP / DNS
                       |
                    LAN
                       |
                   Switch
                       |
             Eltex NTU-RG-5420G-Wac
                 Wi-Fi Access Point
                       |
              Wireless client devices
```

Wireless clients connected to the Eltex should receive their network configuration from the Archer C6.

This avoids introducing a second DHCP server into the same LAN.

The Eltex management IP was retained so that the device could still be administered from the existing network.

---

## 9. Configuration Changes Applied

The archived investigation recorded the following configuration state.

### Eltex

| Setting | Configuration |
|---|---|
| Operating role | Wi-Fi access point |
| Management IP | Retained |
| DHCP server | Disabled |
| 2.4 GHz channel | 11 |
| 2.4 GHz width | 20 MHz |
| 5 GHz channel | 48 |
| 5 GHz width | 40 MHz |
| Wireless security | WPA2/AES |
| WPS | Disabled |
| UPnP | Disabled |
| DLNA | Disabled |
| Samba | Disabled |
| Band Steering | Disabled |

### Archer C6

| Setting | Configuration |
|---|---|
| Primary router | Yes |
| DHCP server | Enabled |
| Smart Connect | Disabled |
| 2.4 GHz channel | 1 |
| 2.4 GHz width | 20 MHz |
| 5 GHz channel | 36 |
| 5 GHz width | 40 MHz |

These values represent the configuration documented in the investigation.

---

## 10. Applying and Saving the Configuration

Changes to wireless settings can temporarily disconnect wireless clients.

When changing a channel or security configuration, the access point may restart its wireless interface.

The configuration process therefore required the following precautions:

1. Apply changes one group at a time.
2. Avoid changing the management IP and wireless settings simultaneously.
3. Expect wireless clients to disconnect temporarily.
4. Reconnect clients after the changes.
5. Verify the resulting configuration.
6. Save or commit the configuration to persistent memory if the firmware requires it.

The Eltex administration interface included a Commit/Reboot operation.

The investigation documented its use after the configuration changes.

A reboot temporarily interrupted wireless connectivity, but the device was expected to return with the saved settings.

---

## 11. Verification

After applying the changes, the configuration was checked against the intended state.

The wireless channel assignments were confirmed:

- Eltex 2.4 GHz — channel 11, 20 MHz.
- Eltex 5 GHz — channel 48, 40 MHz.
- Archer 2.4 GHz — channel 1, 20 MHz.
- Archer 5 GHz — channel 36, 40 MHz.

The security configuration was also checked.

The recorded state confirmed WPA2/AES and that the unnecessary services had been disabled.

The purpose of verification was not simply to check whether the Wi-Fi network appeared in the available networks list.

It was to ensure that the device had actually retained the intended configuration after applying and saving the changes.

---

## 12. What This Configuration Achieved

The changes addressed several independent concerns.

### Wireless coexistence

The access points were assigned separate channels in both frequency bands.

The 2.4 GHz channel width was reduced to 20 MHz, limiting unnecessary spectrum usage.

### Predictability

Automatic channel selection and Smart Connect were removed from the configuration during troubleshooting.

This made the wireless environment easier to inspect and reproduce.

### Compatibility

WPA2/AES was selected as a straightforward security configuration compatible with the existing client devices.

### Reduced attack surface

WPS, UPnP, DLNA, and Samba were disabled because they were not needed for the Eltex access-point role.

### Simplified network architecture

The Archer C6 remained responsible for routing and DHCP.

The Eltex was reduced to the functions required for wireless access and device management.

---

## 13. Limitations

This configuration should not be interpreted as a universal Wi-Fi optimization recipe.

Channel availability and permitted transmit power depend on the regulatory domain.

The best channel in one environment may not be the best channel in another.

Similarly, 40 MHz on 5 GHz is a compromise, not a guarantee of maximum throughput.

The correct configuration depends on:

- Neighboring Wi-Fi networks.
- Client capabilities.
- Physical distance between access points.
- Walls and other obstacles.
- Interference.
- Local regulatory restrictions.
- Actual traffic requirements.

The configuration was selected for the environment observed during this investigation.

---

## 14. Conclusion

The Eltex NTU-RG-5420G-Wac was originally designed as a multifunctional GPON terminal.

Repurposing it as a Wi-Fi access point required more than connecting its LAN port to the existing network.

The wireless configuration had to be adjusted to coexist with the Archer C6, and services that were no longer necessary had to be disabled.

The final configuration used fixed channels, narrower channel widths, WPA2/AES, and a reduced set of enabled services.

The Archer C6 remained the primary router and DHCP server.

The Eltex was left responsible for providing wireless connectivity and maintaining its management interface.

This completed an important part of the repurposing process: the device was no longer configured as a general-purpose gateway, but as a dedicated access point within the existing home network.

---

**End of Part 5**

**Series status:** The wireless configuration and service hardening were documented. The original DNS interception behavior was investigated separately, and the available evidence did not establish a definitive root cause for every DNS anomaly.
