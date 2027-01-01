# SAX1V1R OpenWrt research update — 2026-12-31

This update supersedes the milestone status in the December 29 README. Experimental development only; no installation procedure or supported firmware release is available.

## Progress

- Privileged OEM Linux diagnostics were obtained on the laboratory unit.
- The eMMC user area (7,818,182,656 bytes) and both 4 MiB hardware boot areas were backed up and checksummed. RPMB was not acquired. The primary GPT checksums passed; the alternate GPT header was absent. No GPT repair was attempted.
- The OEM device tree was recovered for offline comparison. The factory kernel is Linux 5.4.164, and the board identifies itself as an IPQ8074/AP-HK07 platform. The observed SoC is IPQ8072A.
- Runtime observations identify five gigabit PHY addresses and one QCA808x-family PHY. Physical Ethernet jack mapping was subsequently confirmed: top, middle and bottom blue jacks correspond to eth1, eth2 and eth3; yellow WAN corresponds to eth5. Actual 2.5 Gbps operation remains untested.
- An LM63 hardware monitor was identified on I2C. Fan control, tachometer behavior and LED wiring require further hardware validation.

## January 1 clarification: OEM management access

Contemporaneous notes from the project author confirm successful authentication to stock LuCI and the separate warehouse web interface. The existing SAX1V1K warehouse credentials were accepted on the laboratory SAX1V1R. Shared credentials and device-specific authentication details are omitted. Internal warehouse operating mode, firmware restoration and custom-image boot remain unverified.
LuCI login:  
user: root  
pass: YOUR ROUTER'S SERIAL, IN CAPS  

Warehouse mode login:  
user: ThylacineGone  
pass: 4p@ssThats10ng  

## Experimental OpenWrt build

A board-specific experimental initramfs FIT was generated for `qualcommax/ipq807x`, device `sercomm_sax1v1r`.

| Property | Value |
|---|---|
| Kernel | Linux 6.18.67 |
| FIT filename | `openwrt-qualcommax-ipq807x-sercomm_sax1v1r-initramfs-uImage.itb` |
| Size | 9,214,900 bytes |
| SHA-256 | `f8aafadb185ace359a1f9c58b568b172a4f892c4ad60042bca25fb988f2346da` |
| Validation | FIT metadata inspected offline |
| Hardware boot | Not demonstrated |

The recorded hash identifies the inspected artifact, not necessarily subsequent rebuilds. FIT parsing succeeded, but no trusted signature was listed. An earlier package installation log contained ownership errors; final embedded filesystem permissions and build completeness require independent verification.

The development design intends to restrict storage writes, disable unvalidated wireless components, avoid persistent installation recipes, and provide conservative thermal safeguards. These measures have not been validated on hardware and must not be treated as guarantees.

## Remaining blockers

- OEM boot logs report enabled secure boot and successful factory image authentication. Independent fuse-state verification and a documented, authorized custom-image boot path remain outstanding.
- PHY interface configuration under OpenWrt, thermal protection and LED support require validation.
- The experimental image has not been booted, flashed or released.
- No supported recovery or persistent installation procedure has been established.

## Next milestones

1. Verify the final build logs, embedded initramfs metadata and board-specific safety configuration offline.
2. Obtain matching GPL source or manufacturer documentation for the board and supported development/recovery interfaces.
3. Validate the hardware configuration through an authorized development boot path before considering persistent installation.

Do not cross-flash SAX1V1K images. Preserve original firmware and calibration data. Raw OEM dumps, credentials, certificates and device-specific identifiers are intentionally excluded from this public update.
