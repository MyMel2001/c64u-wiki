# Commodore 64 Ultimate: Connecting to Telnet BBSes with PETSCII

**A practical setup guide for the Commodore 64 Ultimate (C64U)**  
Prepared: 18 December 2026

This guide explains how to connect a Commodore 64 Ultimate to online bulletin board systems (BBSes) that use Commodore PETSCII graphics and characters. It covers the built-in networking, the bundled terminal, alternative terminal programs, example BBSes, and common fixes.

> **Quick recommendation:** Start with **UltimateTerm**, which is included on the C64 Ultimate's USB software bundle. It is the most straightforward route. If you want another traditional C64 terminal, try **CCGMS** with the C64U's SwiftLink/ACIA modem emulation. On current C64 Ultimate models, **C64U Term** is another community-developed option worth exploring.

## 1. What you need

- A Commodore 64 Ultimate with its supplied USB software stick, or another USB drive containing a C64 terminal program.
- A network connection: Ethernet is simplest to troubleshoot; Wi-Fi works too.
- A PETSCII-capable BBS address (hostname and TCP port).
- A terminal program configured for PETSCII/Commodore 64 mode.

You do **not** need an external telephone modem or a separate Wi-Fi modem. The C64 Ultimate has built-in modem emulation that bridges the C64's software-visible 6551 ACIA (the chip used by SwiftLink-style serial cartridges) to its Ethernet or Wi-Fi connection. The Commodore manual describes this in Chapters 11 and 12.

## 2. Connect the C64 Ultimate to your network

### Ethernet

1. Connect an Ethernet cable from the C64U to your router.
2. Open the C64U menu by briefly moving the Multi Function Switch upward.
3. Open **Wired Network Setup**.
4. Leave **Use DHCP** enabled for a typical home network.
5. Check that **Active IP address** has a real address and is not `0.0.0.0`.
6. If the address has not appeared, leave and re-enter the setup screen to refresh its status.

### Wi-Fi

1. Open the C64U menu by briefly moving the Multi Function Switch upward.
2. Select **Wi-Fi Network Setup**.
3. Choose **Select AP from list** and select your wireless network.
4. Choose **Connect**, enter the Wi-Fi password, and press Return.
5. Return to the Wi-Fi setup screen and check that **Status** says **Link Up** and that the selected access point is shown.

If a hidden network does not appear in the scan, use **Enter AP manually** and enter its network name (SSID), password, and authentication method. The manual notes WPA2-PSK as a common choice.

**Network check:** Before troubleshooting a terminal program, make sure the C64U itself has a working network link and a valid IP address.

## 3. Recommended terminal programs

| Program | Best for | Notes |
|---|---|---|
| **UltimateTerm** | Easiest first connection | Included in the C64U USB software bundle. The official quick-start guide points to `BBS/UltimateTerm/UltimateTerm.d64`; load the BBS client (option 1) and choose a board from its list. |
| **CCGMS (including CCGMS v2021 / CCGMS Future)** | A full-featured classic C64 terminal | Supports 40-column color PETSCII, ASCII and ANSI modes, phonebook/autodial features, and SwiftLink-compatible modem hardware. It uses the C64U's ACIA/SwiftLink emulation. |
| **C64U Term** | A newer C64U-focused alternative | A community fork of UltimateTerm aimed at the 2025/2026 Commodore 64 Ultimate. Its README documents a PETSCII/ASCII toggle (F6), a phonebook, and XMODEM, XMODEM-1K and YMODEM downloads. It requires Software IEC to be enabled and a path assigned for it (drive 11). Check the repository README for the current build/files and limitations. |
| **SyncTERM** (PC/Mac/Linux) | Testing a BBS from another computer | Useful for checking that a board is reachable and that it offers a Commodore screen. Set connection type to Telnet, screen mode to **C64**, and font to **Commodore 64**. It is a desktop client, not a C64U terminal. |
| **MuffinTerm** (Mac/iOS) | A convenient companion client | Useful for trying a BBS from a modern Apple device. It is not a replacement for a terminal running on the C64U itself. |

Downloads and project pages:

- [CCGMS v2021 at 8-Bit Boyz](https://8bitboyz.com/download/ccgms-2021/)
- [C64U Term source and README](https://github.com/nmclaren/c64u-term)
- [SyncTERM](https://syncterm.bbsdev.net/)
- [MuffinTerm](https://muffinterm.app/)

## 4. Easiest method: use the bundled UltimateTerm

The C64U user guide's quick-start section describes this route:

1. Insert the supplied USB stick.
2. Open the Disk File Browser.
3. Browse to `BBS/UltimateTerm`.
4. Run `UltimateTerm.d64` (mount/run the disk image).
5. When UltimateTerm starts, load the BBS client using **option 1**.
6. Select a BBS from the supplied list, or use the program's manual-entry/dialing options if available in your version.
7. Follow the BBS login prompts.

UltimateTerm is intended for PETSCII BBS use, so it is a good first choice when the goal is to see Commodore colors, character graphics, and 40-column layouts correctly.

**Bundle differences:** Folder names and included configuration files can vary by USB bundle/software revision. If your USB stick contains a `runmefirst.cfg` or similarly named setup file alongside the terminal, read its description before running it: configuration files can change C64U settings. The manual setup in the next section is available if you prefer to configure the modem yourself.

## 5. Manual modem setup for CCGMS and other SwiftLink terminals

The C64U modem emulation is disabled by default. To use a classic terminal that expects a SwiftLink-compatible serial modem, enable the 6551 ACIA emulation.

### C64U modem settings

1. Open the C64U menu.
2. Select **Modems** (or **Modem Settings**, depending on firmware/menu wording).
3. Set **ACIA (6551) Mapping** to **DE00/NMI**.
4. Set **Hardware Mode** to **SwiftLink**.
5. Ensure the modem interface is enabled as **ACIA / SwiftLink**, if that setting is shown.
6. Exit the menu and save the settings to flash when prompted.

The official C64U manual uses `DE00/NMI` and `SwiftLink` in its CCGMS example. It warns that the `DE00` I/O area can conflict with other configured features or cartridges. If another cartridge or expansion is using that address, disable the conflicting feature or consult the terminal/expansion documentation before changing the mapping.

### CCGMS settings

In CCGMS, select a SwiftLink-compatible modem profile. The C64U manual gives this as an example configuration:

- **Baud rate:** `19200`
- **Duplex:** `Full`
- **Modem type:** `Swift / Turbo DE`
- **Protocol:** `Punter`

The CCGMS v2021 download notes list `38400` as their suggested baud setting for that release, with **Swift / Turbo DE** selected. Start with the settings recommended for the exact CCGMS build you are using; if the terminal does not behave reliably, try the other documented baud setting. The baud value is part of the terminal/modem emulation setup, not the BBS TCP port.

### Dial a PETSCII BBS

The C64U modem understands a subset of Hayes-style AT commands. To connect, enter `ATDT`, followed by the BBS hostname, a colon, and its TCP port. For example:

```text
ATDT bbs.nodemixaholic.com:8444
```

Press Return to start the connection. Once connected, the remote BBS should send its login screen.

Useful modem commands:

| Command | Purpose |
|---|---|
| `ATDT host:port` | Connect to the named host and TCP port. |
| `ATH` | Hang up / end the connection. |
| `ATZ` | Reset the modem emulation; this drops an active connection. |
| `ATI` | Display modem identification. |

If you use a terminal with an address book, save the hostname and port as a new entry so that you do not need to type the command each time.

## 6. Using C64U Term

[C64U Term](https://github.com/nmclaren/c64u-term) is a community fork of the UltimateTerm codebase aimed primarily at the 2025/2026 Commodore 64 Ultimate.

Its README describes the following setup and controls:

1. Enable **Software IEC** in the C64U configuration.
2. Assign a path for Software IEC to use; the README describes this as drive 11.
3. Load the C64U Term disk/program following the instructions in the repository.
4. Use the arrow keys to navigate the address book; press Return to connect to the selected entry.
5. Add or edit entries with **A/N** or **E**, and save the phonebook with **S**.
6. While connected, press **F6** to toggle PETSCII/ASCII mode. Press **F7** to disconnect.
7. For file downloads, press **F3** and choose a matching transfer protocol. The project recommends YMODEM where the BBS supports it.

C64U Term is community-developed rather than the standard bundled terminal. Check the repository's current README before installing it, particularly if you use a different Ultimate model or firmware revision.

## 7. PETSCII BBSes to try

These are examples whose listings/pages specify a Commodore/PETSCII connection. BBSes are hobby services, so availability and ports can change; check the linked page if a connection fails.

| BBS | Host | Port | Mode / notes |
|---|---|---:|---|
| **C64 Ultimate Club** | `c64u.club` | `6400` | PETSCII required; the C64U community wiki explicitly says ASCII is not supported. |
| **PETSCII.NW (NeuraWeb)** | `petscii.neuraweb.io` | `6400` | Listed as a 40-column PETSCII Commodore BBS. |
| **IDreamtIn8Bits** | `bbs.idreamtin8bits.com` | `6510` | Dedicated C64 port; PETSCII, 40 columns. |
| **Commodore64BBS** | `commodore64bbs.com` | `6464` | Community instructions describe it as a BBS hosted on Commodore Ultimate hardware; availability may vary. |

Example CCGMS dial commands:

```text
ATDT bbs.nodemixaholic.com:8444
ATDT c64u.club:6400
ATDT petscii.neuraweb.io:6400
ATDT bbs.idreamtin8bits.com:6510
ATDT commodore64bbs.com:6464
```

More directories and reference pages:

- [Commodore BBS Directory](https://www.commodorebbs.com/)
- [C64 Ultimate Wiki: BBS information](https://c64u.org/dokuwiki/bbs_s)
- [Telnet BBS Guide: PETSCII.NW](https://www.telnetbbsguide.com/bbs/petscii-nw/)
- [IDreamtIn8Bits BBS connection details](https://www.idreamtin8bits.com/bbs)

## 8. PETSCII, ASCII and ANSI: choose the right mode

These names describe different character/display conventions, not different Internet connection types:

- **PETSCII** is the Commodore character set and screen behavior used by C64 software. A PETSCII BBS can use Commodore-specific graphics, colors, line-drawing characters, and screen control codes.
- **ASCII** is a more limited text character set used by many plain-text services.
- **ANSI** adds terminal control sequences and color conventions common on PC BBSes; it is not the same as native C64 PETSCII.

For a Commodore BBS, use a PETSCII-capable C64 terminal and the BBS's PETSCII port. In C64U Term, use **F6** to switch between PETSCII and ASCII when needed. In SyncTERM, choose **C64** screen mode and the **Commodore 64** font. A BBS may offer separate ports for PETSCII and ANSI/ASCII users, so do not assume its general-purpose port is the Commodore one.

## 9. Troubleshooting

### The terminal says `NO CARRIER` or never connects

- Check that Ethernet or Wi-Fi shows a live connection and that the C64U has a non-zero IP address.
- Verify the hostname spelling and TCP port. Use the exact port listed by the BBS; it may not be the default Telnet port 23.
- Confirm that the BBS is online. Try another PETSCII board or test the same host/port from a PC with SyncTERM.
- With CCGMS, verify that ACIA/SwiftLink emulation is enabled and that the program uses the matching SwiftLink profile.

### You connect, but the screen shows the wrong characters or colors

- Switch the terminal to **PETSCII**, not ASCII or ANSI.
- Confirm that you connected to the BBS's PETSCII port. Some BBSes provide separate ports for C64 and PC terminals.
- Check that the BBS is designed for a 40-column C64 display.
- If using C64U Term, press **F6** to toggle the character mode.

### CCGMS freezes or behaves inconsistently

- Check that the C64U is set to `DE00/NMI` and `SwiftLink`, and that CCGMS uses `Swift / Turbo DE`.
- The `DE00` address can conflict with other hardware features or cartridges. Disable a conflicting device or consult its documentation.
- Try the baud rate documented for your CCGMS version (the C64U manual's example is 19200; the CCGMS v2021 download notes suggest 38400).
- If using the 64K REU buffer in CCGMS v2021, follow that release's notes about the Command Interface setting and I/O conflicts.

### The BBS works in SyncTERM but not on the C64U

- Check whether the BBS requires PETSCII mode, a particular terminal type, or raw TCP/Telnet handling.
- Try UltimateTerm first, then CCGMS or C64U Term. Different terminal programs can handle modem responses and terminal modes differently.
- Check the BBS sysop's instructions for a dedicated C64 port or connection procedure.

### The BBS accepts the connection but login input does not work

- Confirm that the terminal is in an interactive connected state and not still showing modem command mode.
- Try pressing Return once, then follow the BBS prompts.
- If keys appear twice, look for a local-echo setting in the terminal; the correct setting depends on the BBS and terminal.

## 10. Security note

Traditional Telnet is **not encrypted**. Information sent through a Telnet BBS, including a login name and password, may be visible to systems along the network path. Use a unique password for each BBS, do not reuse an important account password, and never enter sensitive personal or payment information into a Telnet session.

## 11. Source links and further reading

The following documentation and project pages were checked while preparing this guide (18 December 2026):

1. [Commodore 64 Ultimate User's Guide (PDF)](https://downloads.commodore-international.com/documentation/C64U/c64u-user-guide-1st-edition.pdf) — Chapter 11 covers Ethernet/Wi-Fi; Chapter 12 covers the 6551 modem emulation, AT commands and BBS connections. The manual is marked 1st Edition, October 2025.
2. [C64 Ultimate Wiki: BBS information](https://c64u.org/dokuwiki/bbs_s) — PETSCII-only C64 Ultimate Club entry and desktop client references.
3. [8-Bit Boyz: CCGMS v2021](https://8bitboyz.com/download/ccgms-2021/) — CCGMS feature list and C64U SwiftLink setup notes.
4. [C64U Term repository](https://github.com/nmclaren/c64u-term) — C64 Ultimate-specific fork, PETSCII/ASCII toggle and transfer controls.
5. [IDreamtIn8Bits BBS](https://www.idreamtin8bits.com/bbs) — current C64 PETSCII port and connection command.
6. [Telnet BBS Guide: PETSCII.NW](https://www.telnetbbsguide.com/bbs/petscii-nw/) — PETSCII BBS hostname, port and software information.
7. [8-Bit Boyz forum: connecting to Commodore64BBS](https://8bitboyz.com/messageboards/commodore-64-ultimate/connecting-to-commodore64bbs-com6464-first-bbs-hosted-on-a-commodore-ultimate-using-ultimateterm-on-your-new-c64-ultimate/) — community walkthrough for UltimateTerm and a C64U-hosted BBS.
8. [C64 OS Networking Guide: Commodore 64 Ultimate](https://c64os.com/c64os/networkingguide/c64ultimate) — additional ACIA/SwiftLink mapping and I/O-conflict notes.

---

**Suggested first session:** connect the C64U to Wi-Fi or Ethernet, launch the bundled UltimateTerm disk, and try a PETSCII-only board such as `c64u.club:6400` or the dedicated C64 port at `bbs.idreamtin8bits.com:6510`. Once that works, save the BBS in the terminal's address book and experiment with CCGMS or C64U Term.
