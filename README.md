[SAX1V1R-OpenWrt-Research-Status.md](https://github.com/user-attachments/files/37000200/SAX1V1R-OpenWrt-Research-Status.md)
# Sercomm SAX1V1R (Spectrum Wi-Fi 6) — OpenWrt port research status

**Report date:** 2027-01-01  
**Last bench investigation:** 2026-12-31 (PST)  
**Status:** Factory backup acquired; experimental OpenWrt FIT built; hardware boot unresolved.

## Scope

This is an independent investigation of a locally owned Sercomm SAX1V1R for eventual OpenWrt support. It is **not** the Askey SAX1V1K or Sagemcom SAX1V1S. The K is a useful reference because of its related Qualcomm platform and existing OpenWrt support, but its images and board configuration are not interchangeable with the R.

A privileged OEM diagnostic session and checksummed eMMC backup have been obtained. An experimental OpenWrt initramfs FIT has been generated and inspected offline, but has not been booted. The factory operating system remains functional.

See the [December 31 research update](docs/2026-12-31-research-update.md). Sections 3–6 below retain earlier bench observations as historical context.

## 1. Hardware

| Component | Observed identification / IC marking | Notes |
|---|---|---|
| Router model | SAX1V1R | Spectrum-branded; manufactured by Sercomm |
| Regulatory product code | IP5446A | FCC ID P27IP5446A |
| SoC | Qualcomm IPQ8072A | IPQ807x, AArch64 |
| DDR4 SDRAM | Nanya NT5AD512W16C4-HR | Transcribed marking; independently verify against PCB photographs |
| Installed memory | 2 GiB | Reported by U-Boot; individual chip density/count not independently verified |
| eMMC | Toshiba/Kioxia THGBMJG6C1LBAIL | 8 GB nominal; 7.28 GiB user area detected by Linux |
| Gigabit Ethernet PHY | Qualcomm QCA8075 | Multiport Ethernet PHY |
| 2.5GbE Ethernet PHY | Qualcomm QCA8081 | WAN-side PHY |
| Wireless IC | Qualcomm QCN5054 | Identified from PCB inspection; exact radio topology not yet established |
| UART header | J5 | Four-pin header |
| Firmware board model | Qualcomm Technologies, Inc. IPQ8074/AP-HK07 | Kernel-reported machine model; does not supersede the observed SoC marking |

The public FCC filing is available at <https://fccid.io/P27IP5446A>. The internal photographs are useful for PCB comparison. Board revision, complete component inventory, GPIO assignments, detailed radio topology, LEDs and thermal-control wiring still require verification.

## 2. UART

The J5 header was identified using voltage measurements and working serial captures.

| Pin | Lab wire color | Router-relative signal | Measured behavior |
|---|---|---|---|
| 1 | Green | GND | 0 V |
| 2 | Blue | TX | Fluctuates during boot |
| 3 | Purple | 3.3 V supply | Approximately 3.31 V steady |
| 4 | Gray | RX | Approximately 2.95–3.0 V on the meter |

**Serial parameters:** 115200 baud, 8 data bits, no parity, one stop bit, no flow control; 3.3 V logic. The colors refer to my attached wires, not necessarily factory wiring. The supply pin was left disconnected when using the external UART adapter.

Two adapters were used: a Flipper Zero UART bridge and an FTDI FT232R USB-TTL adapter. Both captured intelligible boot output. Selection of debug verbosity during Linux preinit was accepted in recorded boots, indicating that input reached the device at that stage. This does not establish that input reaches the later login process.

## 3. Boot chain and factory firmware

| Property | Observed value |
|---|---|
| Early boot | Qualcomm PBL / SBL1 |
| U-Boot | 2016.01 |
| U-Boot build date | 2023-09-26 |
| Sercomm boot version | 0420 |
| Secure boot | Reported enabled |
| Kernel | Linux 5.4.164 |
| Kernel build date | 2026-07-21 |
| BusyBox | 1.34.1-4.0 |
| Factory firmware build | 5.5.1-16-837118-g202607212133-SAX1V1R-prod |
| Factory userspace | OpenWrt-derived Linux with vendor services |
| Root device | GPT-selected eMMC rootfs |
| Kernel console | ttyMSM0, 115200n8 |

Selected boot evidence:

    DRAM:  2 GiB
    secure boot fuse is enabled
    !Kernel image authentication pass
    Rootfs image authentication pass
    Writing to MMC(0)... done

The normal bootloader verifies signed kernel and root filesystem images. The stock firmware also reports an MMC write during ordinary startup; the destination and meaning have not been established. Thus observational boot tests do not guarantee an unchanged storage image.

## 4. Storage layout

Linux reports an 8 GB eMMC with a 7.28 GiB user area, two 4 MiB hardware boot partitions and a 4 MiB RPMB region. The primary GPT exposes 28 partitions. The kernel reports that the alternate GPT is invalid and uses the primary GPT instead. No repair was attempted.

The following names were recovered from partition-add events in the verbose factory boot log. This is a label inventory, **not a dump or verified partition-offset table**.

| Partition | GPT label | Partition | GPT label |
|---|---|---|---|
| p1 | 0:SBL1 | p15 | 0:APPSBL |
| p2 | 0:BOOTCONFIG | p16 | 0:APPSBL_1 |
| p3 | 0:BOOTCONFIG1 | p17 | 0:ART |
| p4 | 0:QSEE | p18 | 0:HLOS |
| p5 | 0:QSEE_1 | p19 | 0:HLOS_1 |
| p6 | 0:DEVCFG | p20 | rootfs |
| p7 | 0:DEVCFG_1 | p21 | 0:WIFIFW |
| p8 | 0:APDP | p22 | rootfs_1 |
| p9 | 0:APDP_1 | p23 | 0:WIFIFW_1 |
| p10 | 0:RPM | p24 | rootfs_data |
| p11 | 0:RPM_1 | p25 | 0:ETHPHYFW |
| p12 | 0:CDT | p26 | 0:BACKUPDATA |
| p13 | 0:CDT_1 | p27 | fw_env |
| p14 | 0:APPSBLENV | p28 | pass_certificate |

The labels suggest redundant firmware components and two root filesystem slots, but the complete boot-selection and upgrade policy is not yet known. Stock logs also identify ART as a radio-calibration source. Calibration and device-specific data must be preserved.

## 5. Access and recovery experiments

| Experiment | Outcome |
|---|---|
| Passive UART capture | Successful from early boot through Linux userspace |
| Interactive serial diagnostics | Input accepted during preinit; no usable login prompt |
| Second UART adapter | FTDI reproduced the missing prompt; not explained solely by the Flipper bridge |
| Normal versus reset-held boot | Alternate Ethernet/LED initialization observed, but stock signed Linux still boots |
| Passive Ethernet capture during startup | No confirmed bootloader download or recovery transfer |
| Local management interface inspection | Successful authenticated access to stock LuCI and warehouse web interface reported in contemporaneous bench notes |
| Isolated WAN DHCP | Successful ordinary DHCP address assignment |
| Isolated DNS and NTP | DNS requests observed; local time synchronization succeeded |
| Offline SAX1V1K comparison | Shared model classification and OEM components identified; manufacturer-specific differences remain |
| Firmware acquisition | Complete eMMC user area and both hardware boot areas subsequently acquired and checksummed |

Privileged OEM diagnostics were subsequently achieved. No interactive U-Boot shell, firmware upload or custom kernel boot has been demonstrated.

### OEM web management access (January 1 clarification)

Stock firmware includes LuCI and a separate warehouse servicing web interface. The project author's contemporaneous Reddit notes record successful authentication to both interfaces on the laboratory SAX1V1R, including acceptance of the existing SAX1V1K warehouse credentials. This is evidence of shared servicing authentication across the two variants, not proof of a shared recovery implementation. Use authorized credentials obtained through the manufacturer or service provider; shared passwords and device-specific authentication details are intentionally omitted. Access to the warehouse web interface does not establish that internal warehouse operating mode was activated or that firmware restoration or custom-image boot is supported.

### Missing serial console

A verbose Linux boot contains:

    procd: Parsing inittab - ttyMSM0::askfirst:/bin/login
    procd: Launched new askfirst action, pid=196

Nevertheless, no activation or login prompt follows in the captured window. The independent FTDI recording reproduces this twice. The later idle capture and a single ordinary terminal-input diagnostic produced no response.

The parent-process launch message is not proof that the child successfully acquired its controlling terminal, executed the helper or displayed a prompt. The cause remains unresolved without matching R binaries or runtime state. The K's helper is not necessarily identical.

### Reset-held boot

The audited FTDI reset experiment contains eight early-boot segments: five show an alternate Ethernet/LED initialization path and three show the thermal-loop marker. All eight subsequently boot stock Linux. These are recorded boot segments, not a verified count of distinct physical resets. No documented recovery shell or transfer was observed.

### Isolated network observations

The WAN client accepts an ordinary DHCP lease without the requested vendor provisioning options. A local NTP service advertised through DHCP corrected the router's clock from July 2026 to the actual December date. DNS queries included public time servers and names associated with CUJO AI and SamKnows. Later captures may also contain downstream Wi-Fi client traffic, so not every DNS request can be attributed to factory firmware.

The network was kept isolated from external provisioning infrastructure. No provisioning service was impersonated and no firmware was supplied.

## 6. Comparison with the Askey SAX1V1K

Offline analysis of an existing K factory dump identified shared Spectrum warehouse/provisioning code that references the R, as well as model-dependent interface and thermal-service selection. The K's factory askfirst implementation is also available for comparison.

However, the R uses a different U-Boot implementation, a different Linux/BusyBox build and a different storage layout in the later GPT partitions. Manufacturer-specific LED, fan and network hardware behavior cannot be inferred directly from the K.

**Do not cross-flash SAX1V1K images or execute K-specific installation procedures on the R.**

## 7. December 31 hardware and firmware findings

| Physical jack | OEM interface | Datapath | PHY address | Advertised maximum |
|---|---|---|---|---|
| Top blue (nearest reset) | eth1 | DP2 | 0x01 | 1 Gbps |
| Middle blue | eth2 | DP3 | 0x02 | 1 Gbps |
| Bottom blue | eth3 | DP4 | 0x03 | 1 Gbps |
| Yellow WAN | eth5 | DP6 | 0x1c | 2.5 Gbps |

Jack mapping was tested with a TP-Link RE605X as link partner. DP1 and DP5 were administratively down and have no identified physical jack. Actual 2.5 Gbps operation and internal SerDes configuration remain untested.

The OEM uses Open vSwitch 2.12.0 (schema 8.0.0), OpenSync and Qualcomm NSS. Both APPSBL copies are identical 640 KiB ARM32 ELF images, SHA-256 `5c31c177b794e6a2bd9276a1af19cca0c15dc674f9864c0fab4bea9d5099265e`. The saved OEM kernel configuration confirms standard kexec is disabled.

The eMMC user area and both hardware boot areas were backed up; RPMB was not acquired. The experimental Linux 6.18.67 initramfs FIT is 9,214,900 bytes and has not been booted or flashed. Final filesystem metadata and safety measures require validation. No supported custom-image boot path is established.

## 8. OpenWrt port milestones

| Milestone | Status |
|---|---|
| Major component identification | Substantially complete |
| UART identification and boot logging | Complete |
| GPT label inventory | Complete |
| Factory firmware backup | Acquired and checksummed |
| Exact factory DTB | Extracted |
| Privileged OEM diagnostics | Achieved; U-Boot console unresolved |
| Device tree and board support | Experimental FIT built; hardware unvalidated |
| RAM boot of OpenWrt | Not demonstrated |
| Persistent installation and recovery | Not developed |

The likely OpenWrt target is `qualcommax/ipq807x`, based on the SoC family. That is a candidate target, not evidence that an existing build will boot.

## 9. Next steps / community assistance

The immediate milestones are offline image validation and obtaining matching GPL source or manufacturer documentation for supported development and recovery. The original eMMC backup must be preserved; RPMB is separate and was not acquired.

Firmware acquisition would help recover board definitions and understand the console behavior, but would not by itself establish a custom-image execution or installation procedure.

I would particularly appreciate help from anyone who has:

- A matching SAX1V1R factory firmware archive or corresponding GPL source.
- Additional PCB photographs and confirmed component markings.
- Experience with documented recovery or service interfaces on IP5446A.
- A verifiable factory device tree or board-level Linux configuration.
- Experience with professional eMMC imaging while preserving the original board.
- Existing, reproducible OpenWrt development for the R variant.

Raw factory images, device identifiers, certificates, passwords, and full unredacted provisioning captures are intentionally not included in this public report.

**Project state:** experimental image built; awaiting validation and a documented custom-image boot path. No persistent installation has been developed.
