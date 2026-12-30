<a name="top"></a>

<a href="https://www.electroanalog.com">
  <img src="https://electroanalog.github.io/img/electroanalog_logo.png" alt="Electroanalog" width="270px" />
</a>

# Sega CD Enhanced BIOS Project

**Hybrid Extended Region-Free BIOS for Sega CD Model 1 & Model 2**

Sega CD E-BIOS is an Enhanced BIOS that integrates the original startup graphics and audio of both Sega CD models into each firmware version. Users can select either original startup theme or independently combine Model 1 and Model 2 animation and music, while retaining the native CD Player and model-specific hardware behavior.

Region Free support, enhanced input handling and optional customization extend the original firmware. The native startup theme is selected by default; DISC ID and 32X Neptune are disabled, while Autorun is enabled.

## Table of Contents

- [Enhanced CD Player & Configuration Menu](#enhanced-cd-player--configuration-menu)
- [Customizable Startup Themes](#customizable-startup-themes)
- [Enhanced On-Screen Display](#enhanced-on-screen-display)
- [Disc Identification - DISC ID](#disc-identification--disc-id)
- [Autorun](#autorun)
- [32X Neptune Theme](#32x-neptune-theme)
- [Region Free](#region-free)
- [Automatic Settings Persistence](#automatic-settings-persistence)
- [Enhanced Input Engine & Mega Mouse](#enhanced-input-engine--mega-mouse)
- [Feature Comparison](#feature-comparison)
- [Downloads & Installation](#downloads--installation)
- [Try Sega CD E-BIOS Before Installing](#try-sega-cd-e-bios-before-installing)
- [Preparing BIOS Images (Byte-Swapping)](#preparing-bios-images-byte-swapping)
- [Flashing BIOS to IC (Programmers and Adapters)](#flashing-bios-to-ic-programmers-and-adapters)
- [Troubleshooting - Black Screen / No Boot](#troubleshooting--black-screen--no-boot)
- [Distribution](#distribution)
- [Modular Development](#modular-development)
- [Credits](#credits)

------------------------------------------------------------------------


------------------------------------------------------------------------

## Enhanced CD Player &amp; Configuration Menu

The enhanced OPTIONS menu is accessed through OPTION in the original CD Player. On Model 2, MEMORY and OPTION are both accessible when no disc is inserted. The RESTART option returns directly from the CD Player to the startup screen without resetting the console.

<p align="center">
<img alt="Model 1 CD Player" src="images/01-model-1-cd-player.png" width="48%"/>
<img alt="Model 2 CD Player - NO DISC" src="images/02-model-2-cd-player-no-disc.png" width="48%"/>
</p>

<p align="center"><sub>Model 1 CD Player   |   Model 2 CD Player - NO DISC</sub></p>

<p align="center">
<img alt="Enhanced OPTIONS menu" src="images/03-enhanced-options-menu.png" width="48%"/>
<img alt="STARTUP SCREEN menu" src="images/04-startup-screen-menu.png" width="48%"/>
</p>

<p align="center"><sub>Enhanced OPTIONS menu   |   STARTUP SCREEN menu</sub></p>

------------------------------------------------------------------------

## Customizable Startup Themes

Independent graphics (GFX) and background music (BGM) engines allow both systems to reproduce the original Model 1 and Model 2 startup presentations. CUSTOM mode allows animation and music to be selected independently.

<p align="center">
<img alt="Sega CD Model 1 startup theme running on a Sega CD Model 2 with E-BIOS v2.27" src="images/05-sega-cd-model-1-startup-theme-running-on-a-sega-cd-model-2-with-e.png" width="48%"/>
<img alt="Independent GFX / BGM selection" src="images/06-independent-gfx-bgm-selection.png" width="48%"/>
</p>

<p align="center"><sub>Sega CD Model 1 startup theme running on a Sega CD Model 2 with E-BIOS v2.27   |   Independent GFX / BGM selection</sub></p>

------------------------------------------------------------------------

## Enhanced On-Screen Display

Integrated OSD indicators provide visual feedback during the startup screen. Model 1 supports electronic tray ejection without restarting the system; Model 2 provides open-lid indication using the same blinking OSD icon.

<table><thead><tr><th>OSD indicator</th><th>Function</th></tr></thead><tbody><tr><td><img alt="Speaker with X" src="images/07-speaker-with-x.png" width="48"/></td><td><strong>MUTE ON</strong><br/>Startup music is muted.</td></tr><tr><td><img alt="Speaker with sound waves" src="images/08-speaker-with-sound-waves.png" width="48"/></td><td><strong>MUTE OFF</strong><br/>Startup music is restored. The MUTE OFF icon is displayed for 2 seconds.</td></tr><tr><td><img alt="Shared tray/lid icon" src="images/09-shared-tray-lid-icon.png" width="48"/></td><td><strong>EJECT (blinking)</strong><br/>Model 1: electronic tray open/eject status. Model 2: open CD lid indication.</td></tr><tr><td><img alt="DISC ID - FLASHBACK" src="images/10-disc-id-flashback.png" width="156"/></td><td><strong>DISC + Text ID</strong><br/>Spinning CD icon with game title or audio CD identification when DISC ID is enabled.</td></tr></tbody></table>

<sub>All indicators are reconstructed from native BIOS bitmap resources, including the DISC palette and proportional title font. The DISC illustration shows one animation frame.</sub>

<table><tr><td align="center" valign="middle" width="50%"><img alt="MUTE - Model 1" src="images/11-mute-model-1.png" width="100%"/><br/><sub>MUTE - Model 1</sub><br/></td><td align="center" valign="middle" width="50%"><img alt="EJECT - Model 1" src="images/12-eject-model-1.png" width="100%"/><br/><sub>EJECT - Model 1</sub><br/><img alt="Open CD lid - Model 2" src="images/13-open-cd-lid-model-2.png" width="100%"/><br/><sub>Open CD lid - Model 2</sub><br/></td></tr></table>

------------------------------------------------------------------------

## Disc Identification - DISC ID

An animated spinning CD icon appears upon successful disc recognition, accompanied by the game title or audio CD identification. Long titles scroll automatically, and text fades out after display. Disc information can be recalled or dismissed using the controls. Disabling DISC ID suppresses both the icon and the text to preserve the OEM appearance.

Game titles are retrieved directly from the 48-byte **Overseas Game Title** field in the Sega CD disc header, at offset `0x150` of the first logical data sector. The sector already loaded by the native BIOS disc recognition routine is reused, without an additional disc read or an external game database.

Audio CDs are identified through the native BIOS disc-type detection mechanism and displayed using the fixed label **AUDIO CD**. CD-TEXT is not used.

**Default:** OFF.

<table><tr><td align="center" valign="middle" width="50%"><img alt="Sega CD Model 2 startup theme running on a Sega CD Model 1 with E-BIOS v1.27 and DISC ID enabled." src="images/14-sega-cd-model-2-startup-theme-running-on-a-sega-cd-model-1-with-e.png" width="100%"/><br/><sub>Sega CD Model 2 startup theme running on a Sega CD Model 1 with E-BIOS v1.27 and DISC ID enabled.</sub><br/></td><td align="center" valign="middle" width="50%"><img alt="Long game title - Model 2" src="images/15-long-game-title-model-2.png" width="100%"/><br/><sub>Long game title - Model 2</sub><br/><img alt="Audio CD detected (reconstructed from native BIOS graphics)" src="images/16-audio-cd-detected-reconstructed-from-native-bios-graphics.png" width="100%"/><br/><sub>Audio CD detected</sub><br/></td></tr></table>

------------------------------------------------------------------------

## Autorun <img alt="Autorun menu icon" src="images/17-autorun-menu-icon.png" width="24"/>

Automatically launches the inserted game disc without requiring manual START input. AUTORUN can be disabled through the OPTIONS menu.

**Default:** ON.

------------------------------------------------------------------------

## 32X Neptune Theme

An optional Neptune planetary theme is available for both startup presentations. The 32X NEPTUNE option appears when SEGA 32X hardware is detected.

The Neptune theme is an ideal visual customization for a [Cosam Neptune](https://github.com/Board-Folk/Neptune) build housed in a [Neptune-style shell (PROJECT NEPTUNE)](https://www.pcbway.com/project/shareproject/PROJECT_NEPTUNE_8295fd26.html) and connected to a Sega CD, matching the startup presentation to the custom console.

**Default:** OFF.

<p align="center">
<img alt="Neptune theme" src="images/18-neptune-theme.png" width="48%"/>
<img alt="32X-specific menu option" src="images/19-32x-specific-menu-option.png" width="48%"/>
</p>

<p align="center"><sub>Neptune theme   |   32X-specific menu option</sub></p>

------------------------------------------------------------------------

## Region Free

Supports US, European and Japanese game discs while preserving the original regional CD Security Screens (CDSS) and SEGA licensing presentation.

<p align="center">
<img alt="Japan CDSS" src="images/20-japan-cdss.png" width="48%"/>
<img alt="US / Europe CDSS" src="images/21-us-europe-cdss.png" width="48%"/>
</p>

<p align="center"><sub>Japan CDSS   |   US / Europe CDSS</sub></p>

------------------------------------------------------------------------

## Automatic Settings Persistence

Configuration settings are automatically stored in internal Backup RAM (SRAM/FRAM) as `SEGACD_BSET`, visible in the Memory Manager, and restored at startup. No manual save operation is required.

<p align="center">
<img alt="SEGACD_BSET - Memory Manager" src="images/22-segacd-bset-memory-manager.png" width="48%"/>
</p>

<p align="center"><sub>SEGACD_BSET - Memory Manager</sub></p>

------------------------------------------------------------------------

[Back to top](#top)

## Enhanced Input Engine &amp; Mega Mouse

The Input Scanner Daemon (ISD) extends controller functionality by distinguishing instant button presses from extended presses while preserving the original OEM button assignments.

### Control Pad - Startup Screen

<table><thead><tr><th>Button</th><th>Instant press (Model 1 &amp; 2)</th><th>Hold 0.5 s (Model 1)</th><th>Hold 0.5 s (Model 2)</th></tr></thead><tbody>
<tr><td><strong>A</strong></td><td>CD Player</td><td>DISC ID</td><td>DISC ID</td></tr>
<tr><td><strong>B</strong></td><td>CD Player</td><td>MUTE</td><td>MUTE</td></tr>
<tr><td><strong>C</strong></td><td>CD Player</td><td>EJECT</td><td>Not assigned</td></tr>
<tr><td><strong>START</strong></td><td>Load game</td><td>Not assigned</td><td>Not assigned</td></tr>
</tbody></table>

Extended button presses provide access to additional BIOS functions without interfering with the original short-press commands. Electronic tray ejection is exclusive to Model 1.

### Mega Mouse

Model 1 gains Mega Mouse support, which is absent from its original BIOS. Model 2 retains its native Mega Mouse support. Both enhanced BIOS versions provide free pointer movement, improved selection feedback and extended button functionality.

### Retro-Bit Wireless Controller Compatibility Fix (Model 2 Only)

The original Model 2 BIOS includes native Mega Mouse support, which can cause input detection issues with certain third-party wireless controllers, including Retro-Bit models. Sega CD E-BIOS incorporates a compatibility fix that improves wireless controller detection while preserving native Mega Mouse functionality.

------------------------------------------------------------------------

[Back to top](#top)

## Feature Comparison

<table>
<thead>
<tr>
<th>Feature</th>
<th style="text-align:center">Model 1</th>
<th style="text-align:center">Model 2</th>
</tr>
</thead>
<tbody>
<tr>
<td>Region Free / Original CDSS</td>
<td style="text-align:center">Yes</td>
<td style="text-align:center">Yes</td>
</tr>
<tr>
<td>Enhanced OSD / Tray-lid indicator</td>
<td style="text-align:center">Yes</td>
<td style="text-align:center">Yes</td>
</tr>
<tr>
<td>Electronic tray eject control</td>
<td style="text-align:center">Yes</td>
<td style="text-align:center">No</td>
</tr>
<tr>
<td>Enhanced OPTIONS / Startup themes</td>
<td style="text-align:center">Yes</td>
<td style="text-align:center">Yes</td>
</tr>
<tr>
<td>DISC ID / 32X Neptune / AUTORUN</td>
<td style="text-align:center">Yes</td>
<td style="text-align:center">Yes</td>
</tr>
<tr>
<td>Enhanced input / Mega Mouse</td>
<td style="text-align:center">Yes</td>
<td style="text-align:center">Yes</td>
</tr>
<tr>
<td>Automatic settings persistence</td>
<td style="text-align:center">Yes</td>
<td style="text-align:center">Yes</td>
</tr>
</tbody>
</table>

------------------------------------------------------------------------

## Downloads & Installation

Download the IPS patch for your system from the repository’s [Releases](https://github.com/Electroanalog/SegaCD_E-BIOS/releases) section.

<table>
<thead>
<tr>
<th>Target system</th>
<th>Required OEM BIOS</th>
<th>OEM ROM CRC32</th>
<th>E-BIOS version</th>
<th>Patched ROM CRC32</th>
<th>Patched ROM checksum</th>
</tr>
</thead>
<tbody>
<tr>
<td>Sega CD Model 1</td>
<td>v1.10 US</td>
<td><code>C6D10268</code></td>
<td>v1.27</td>
<td><code>ABA959ED</code></td>
<td><code>DFFD</code></td>
</tr>
<tr>
<td>Sega CD Model 2</td>
<td>v2.00W US</td>
<td><code>9F6F6276</code></td>
<td>v2.27</td>
<td><code>50E9AD33</code></td>
<td><code>F43F</code></td>
</tr>
</tbody>
</table>

Verify the OEM ROM CRC32 before applying the corresponding IPS patch to an unmodified 128 KiB (131,072 bytes) OEM BIOS ROM in its original, non-byte-swapped file byte order.

After patching, verify both the patched ROM CRC32 and the internal Sega ROM checksum before use.

All CRC32 values are calculated over the entire ROM file in its original byte order.

------------------------------------------------------------------------

## Try Sega CD E-BIOS Before Installing

Users are encouraged to try E-BIOS on their own systems using a compatible ROM cartridge, such as the Mega EverDrive, before replacing the original BIOS IC. No hardware modification is required for this initial evaluation.

- **With a physical Sega CD:** copy the patched BIOS ROM (without byte-swapping) to any regular ROM directory on the cartridge's SD card. Select the BIOS file and launch it as a regular ROM. E-BIOS will automatically take control of the connected Sega CD hardware.

- **Without a physical Sega CD (Mega EverDrive PRO only):** the integrated Mega-CD core supports BIOS files stored in `/MEGA/bios/`. To use E-BIOS as the default US BIOS, rename the patched ROM to `mcd-us.bin`. Alternatively, place it in an individual CD game directory as `bios.bin`.

A physical Sega CD is required to evaluate hardware-specific features, including Model 1 tray control and Model 2 lid status.

If E-BIOS meets your requirements, it can be permanently integrated into the Sega CD by programming a compatible replacement EPROM.

------------------------------------------------------------------------

## Preparing BIOS Images (Byte-Swapping)

The 128 KiB BIOS image requires pairwise 16-bit byte-swapping before programming a 27C1024 EPROM with the programmer configuration described below.

1.  Keep the original patched ROM for use with emulators and ROM cartridges.

2.  Create a separate copy named `BIOS.bin` for EPROM programming.

3.  Swap each pair of adjacent bytes (16-bit words). For example:

    ``` text
    Original:      12 34 AB CD
    Byte-swapped:  34 12 CD AB
    ```

4.  Confirm that the resulting file remains exactly 131,072 bytes (128 KiB).

Byte order can be inspected with [HxD](https://mh-nexus.de/en/hxd/). The conversion can be performed using the byte-swap option in XGPro (XGecu Pro) or the command-line utility [SwapEndian.exe](https://raw.githubusercontent.com/Electroanalog/SAT-SRB/main/util/SwapEndian.zip), available from the SAT-SRB project.

Example (Windows, using the separate EPROM copy):

``` text
SwapEndian BIOS.bin
```

**Important:** Apply the IPS patch before byte-swapping. Swap the image only once, either externally or in the programmer software. No merging or padding is required.

------------------------------------------------------------------------

[Back to top](#top)

## Flashing BIOS to IC (Programmers and Adapters)

Recommended replacement device: **M27C1024 (27C1024)** UV EPROM.

<table>
<thead>
<tr>
<th>Specification</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr>
<td>Capacity</td>
<td>1 Mbit (128 KiB)</td>
</tr>
<tr>
<td>Organization</td>
<td>64K × 16 bits</td>
</tr>
<tr>
<td>Package</td>
<td>DIP40 (windowed ceramic EPROM)</td>
</tr>
<tr>
<td>Programmer</td>
<td>XGecu T48 (TL866-3G) or compatible programmer</td>
</tr>
<tr>
<td>Programmer software</td>
<td>XGPro</td>
</tr>
<tr>
<td>Programming adapter</td>
<td>Not required for DIP40 on the T48</td>
</tr>
<tr><td>Recommended IC socket</td><td>40-pin wide DIP (DIP-40 / 600 mil), through-hole, 2.54 mm pin pitch, 15.24 mm row spacing; low-profile turned-pin type recommended</td></tr></tbody>
</table>

1.  Select the exact EPROM device and manufacturer in XGPro, for example `M27C1024 @DIP40` for the ST device.
2.  Insert the EPROM in the ZIF socket as indicated by the programmer software and perform a blank check.
3.  Load the 128 KiB byte-swapped binary, with any additional byte-swap option disabled if the file has already been converted.
4.  Program the EPROM using the selected device profile and perform a full verification against the loaded buffer.
5.  If the original BIOS IC must be desoldered from a compatible DIP-40 footprint, solder a 40-pin wide DIP socket (600 mil / 15.24 mm row spacing, 2.54 mm pin pitch) to the PCB. A low-profile turned-pin socket is recommended, provided there is sufficient enclosure clearance. This allows future BIOS replacement and servicing without repeated desoldering.
6.  With power disconnected, install the programmed EPROM in place of the original BIOS IC, checking the board revision, pinout, package compatibility and pin 1 orientation. Retain the original IC or a backup of its contents.

A successfully programmed and correctly installed EPROM makes E-BIOS available at every power-on without requiring a ROM cartridge.

**Important:** An already programmed UV EPROM must be erased with a suitable UV eraser before reuse. Hardware installation may require desoldering or a board-specific adapter; verify compatibility before proceeding.

------------------------------------------------------------------------

### Troubleshooting - Black Screen / No Boot

Programming the EPROM without the required byte-swapping will typically result in a black screen, preventing the Sega CD from booting.

If this occurs after installation, switch off the console and check the following:

- Verify that the BIOS image was correctly byte-swapped exactly once.
- Verify that the EPROM was successfully programmed and passed the programmer's verification process.
- Ensure that the EPROM is correctly oriented and fully inserted into the DIP socket, with no bent or misplaced pins.
- Inspect all socket solder joints for poor connections, solder bridges or damaged PCB pads.

A black screen does not necessarily indicate a defective BIOS image. Incorrect byte order or hardware installation issues can produce the same symptom.

------------------------------------------------------------------------
[Back to top](#top)

## Distribution

Only IPS patches are distributed. Original BIOS ROM images and source code are not included.

Sega CD E-BIOS is an independent project and is not affiliated with SEGA.

------------------------------------------------------------------------

## Modular Development

Functional modules were developed independently and subsequently integrated into the Model 1 v1.27 and Model 2 v2.27 releases.

<table><thead><tr><th>Module</th><th>Functional scope</th></tr></thead><tbody><tr><td>RFP - Region Free Plus</td><td>Regional compatibility and original CDSS presentation</td></tr><tr><td>DGE - Dual Graphics Engine</td><td>Model 1 / Model 2 startup graphics</td></tr><tr><td>AMX - Audio Model Extended</td><td>Model 1 / Model 2 startup audio</td></tr><tr><td>MENU</td><td>Configuration interface and startup options</td></tr><tr><td>ISD - Input Scanner Daemon</td><td>Enhanced input detection and command handling</td></tr><tr><td>OSD - On-Screen Display</td><td>Visual status indicators and disc information presentation</td></tr><tr><td>BBS - BRAM Boot Settings</td><td>Automatic configuration storage and restoration</td></tr></tbody></table>

------------------------------------------------------------------------

## Credits

Concept, creative direction, feature design, modular development, system integration and validation by **Electroanalog® VICE** (2026).

Technical contributions regarding audio and graphics compression formats by **Pyke**.

Based on the original SEGA CD Model 1 v1.10 and Model 2 v2.00W BIOS architectures.

Development supported by the official **[Mega-CD technical documentation](https://segaretro.org/Mega-CD_official_documentation)**.

SEGA CD v2.00W BIOS disassembly by **[DarkMorford](https://github.com/DarkMorford/scd-bios-disassembly)**, used as a technical reference.

AI-assisted engineering was used to translate human-defined specifications into Motorola 68000 assembly code and binary patches under human direction.

### About Electroanalog® VICE

Custom hardware, firmware and electronic circuit development for retro gaming consoles and vintage electronics.  
Official website: **[www.electroanalog.com](https://www.electroanalog.com)**

---

*SEGA, Sega CD, Mega-CD and 32X are trademarks or registered trademarks of SEGA Corporation. All rights reserved.*
