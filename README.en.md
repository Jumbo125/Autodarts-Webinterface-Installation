<p align="center">
  <a href="README.md">🇩🇪 Deutsch</a> | 🇬🇧 English
</p>

<h1 align="center">Autodarts Raspberry Images</h1>

---

<h2 align="center">🚀 Autodarts 3.0 and higher – One-Click Installation</h2>

<p align="center">
  <strong>For everyone still running an older version of Autodarts:</strong><br>
</p>

<p align="center">
  <a href="https://youtu.be/E55NIZKzLyM?si=zCe3rvS-UROSinny">
  </a>
</p>

<p align="center">
  🎥 <strong><a href="https://youtu.be/E55NIZKzLyM?si=zCe3rvS-UROSinny">Watch the one-click installation video tutorial</a></strong>
</p>

<p align="center">
  ✅ <strong>Important for new installations:</strong> The download images already include a preconfigured <strong>Autodarts</strong> installation. The new Raspberry Pi 3 image comes with <strong>Autodarts 3.0</strong>. No additional installation is required.
</p>

---

<p align="center">
  <a href="https://youtu.be/vZOtYZ-dGQs"> 
    <img src="https://img.youtube.com/vi/vZOtYZ-dGQs/maxresdefault.jpg" alt="Preview video" width="400">
  </a>
</p>

<h2 align="center">
  <a href="https://youtu.be/vZOtYZ-dGQs">Watch preview video</a>
</h2>

<p align="center">
  Prepared <strong>Autodarts</strong> images for <strong>Raspberry Pi 3</strong>, <strong>Raspberry Pi 4</strong> and <strong>Raspberry Pi 5</strong>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-3%20%7C%204%20%7C%205-C51A4A" alt="Raspberry Pi 3, 4 & 5">
  <img src="https://img.shields.io/badge/Autodarts-Ready-success" alt="Autodarts Ready">
  <img src="https://img.shields.io/badge/Webpanel-Included-blue" alt="Webpanel Included">
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-black" alt="All Rights Reserved">
</p>

<p align="center">
  <img src="docs/images/Webpanel_english.png" alt="Autodarts Raspberry Images Preview" width="70%">
</p>

<p align="center">
  <em>Click the preview image to watch the video.</em>
</p>

---

## 🇬🇧 English

### Description

This project provides preconfigured images for **Raspberry Pi 3**, **Raspberry Pi 4** and **Raspberry Pi 5**, tailored for use with **Autodarts**.

**ADDITIONAL NOTE: Please update the web panel as soon as possible whenever a new version is available so you always have the latest features.**

- **Raspberry Pi 3**: **New!** Headless installation with **Autodarts 3.0** (64-bit, Debian 13 Trixie). No connected screen required; tested with active dart detection, Caller and WLED.  
  **[download_LINK](https://autodarts-pi3-download.peter-2b8.workers.dev/download)**

- **Raspberry Pi 4**: Headless installation including QR codes. **Now also usable with a monitor:** 
"I only recommend this setup with a monitor if you don't mind sacrificing some speed and visual appeal. For smooth performance, be sure to activate the monitor in the web panel after installing and use the 'Autodarts Layouts' extension to turn off animations."
  **[download_LINK](https://autodarts-pi4-download.peter-2b8.workers.dev/download)**
  
- **Raspberry Pi 5**: Full installation with graphical user interface including QR codes  
  Autodarts starts automatically when the system boots, so the setup is ready to use immediately.
  **NEW** **Since update 1.660, you can switch between headless and standard operation.**
  **[download_LINK](https://autodarts-pi5-download.peter-2b8.workers.dev/download)**

---

**Installation** --> Select `Use custom image`

<p align="left">
  <img src="docs/images/Raspi_imager_1.jpg" alt="Autodarts Raspberry Images Preview" width="20%">
  <img src="docs/images/Raspi_imager_2.jpg" alt="Autodarts Raspberry Images Preview" width="20%">
</p>

[Video_Installation_1#Verbinden](https://youtu.be/MPp4fZqoqj4)

[Video_Installation_2#Erster Start](https://youtu.be/VT4V8c9nuxs)

[Video_Installation_3#WLED](https://youtu.be/ccjEAH0Mx2Q)

---

### Supported systems

#### Raspberry Pi 3 – Headless installation

The **Raspberry Pi 3** can run **Autodarts 3.0** without an attached monitor. You can operate it from another device, such as a smartphone, tablet or PC.

In a real-world test, automatic dart detection worked while playing, alongside **Caller and WLED**. Because the Pi 3 has less processing headroom, **headless operation** is the intended setup.

To get started, you need the cameras and a working network connection.

#### Raspberry Pi 4 – Headless or monitor operation
<p align="left">
  <img src="docs/images/Raspberry_Pi_4_installation.jpg" alt="Autodarts Raspberry Images Preview" width="20%">
</p>
The **Raspberry Pi 4** can still be used as a **headless system**. In this mode, **no monitor, mouse or keyboard** is required.

**New: Using a monitor is now possible too.** For smoother visuals, demanding on-screen effects are reduced. For example, flying darts and animated score changes appear without their usual movement. **Scores and key match information remain visible.** This makes the display simpler and reduces the workload. Some delays when navigating may still occur on a Pi 4.

For **headless operation**, only the following components are needed:

- the cameras
- for network access, either an Ethernet cable, built-in Wi-Fi (with the access point disabled), or a compatible USB Wi-Fi adapter (with the access point enabled)

For **monitor operation**, add a connected display.

**In headless mode**, you can operate the system from another device, for example:

- tablet
- notebook
- PC
- smartphone

#### Raspberry Pi 5 – Full Installation

<p align="left">
  <img src="docs/images/Raspberry_Pi_5_installation.jpg" alt="Autodarts Raspberry Images Preview" width="30%">
</p>

The Raspberry Pi 5 version is intended as a **full installation with a graphical user interface**.

**NEW: Headless mode can now be enabled directly in the web panel, so both operating modes are possible!**

Required components:

- Monitor
- Mouse
- Keyboard
- Network connection via Ethernet cable, built-in Wi-Fi (with the access point disabled), or USB Wi-Fi adapter (with the access point enabled)

After startup, Autodarts opens automatically in the browser.

---

### Hardware requirements

#### Raspberry Pi 3

- **1 GB RAM** (standard Raspberry Pi 3 configuration)
- **headless mode** without a monitor intended
- adequate cooling recommended

#### Raspberry Pi 4

- at least **2 GB RAM** for headless operation
- **4 GB RAM recommended** for monitor use (tested configuration)
- **active cooling required**

**Note:**  
Headless operation remains the most resource-efficient choice for the Raspberry Pi 4. **Autodarts can also be displayed on a monitor** with simplified visuals: demanding animations are removed or significantly reduced. This lowers the browser workload, although navigating the interface may still feel slower than on more powerful hardware.

#### Raspberry Pi 5

- at least **4 GB RAM**
- **active cooling required**

---

### Network and initial configuration

By default, an **access point** is created when the Raspberry Pi starts. **Since web panel version 2.200, the access point can alternatively be disabled in the web panel.** The Raspberry Pi's built-in Wi-Fi can then be used to connect to your home network – **without an additional USB Wi-Fi adapter**.

**Default credentials**

- **Wi-Fi name:** `Autodartsinstall1`
- **Password:** `Autodarts1234`  
  **If you have multiple dartboards, the access point can be renamed.**

  If anyone ever needs the login name for installations, etc., this is only available starting with the image file dated 28 March 2026.
  - Name: Autodart
  - Password: Autodarts1234

While the access point is enabled, connect to its Wi-Fi network and open the web interface at:

`http://10.77.0.1`

**IMPORTANT:** Use the access point for configuration only, not for playing. For gameplay, switch back to your usual home/internet Wi-Fi.

**With the access point disabled:** The `Autodartsinstall1` Wi-Fi network and `http://10.77.0.1` access via that network are no longer available. Instead, open the web interface using the Raspberry Pi's address on your home network. **Before disabling the access point, make sure the Raspberry Pi is connected to your home network and can be reached through it.**

Optionally, you can scan **QR_Code_1** to connect and **QR_Code_2** to open the web interface.  
The QR code layout is designed so it can be printed and attached to the camera arm. See the download link.

<p align="center">
  <img src="docs/images/QR Codes.png" alt="Autodarts Raspberry Images Preview" width="10%">
</p>

The image is designed to be printed as a photo (10x15 cm)  
(for example at Bipa, dm, or other stores with photo printing).  
If the access point name is changed, different QR codes can also be generated and printed.

Changing the access point name is only necessary if multiple dartboards (Raspberry Pis) are used in the same room.

[Link to the QR codes](https://github.com/Jumbo125/Autodarts-Webinterface-Installation/releases/download/V1/QR_Codes.zip)

---

### Connection to your home network

**New since web panel version 2.200:** A USB Wi-Fi adapter is **no longer always required**. You can choose between two modes:

1. **Access point enabled (default):** The built-in Wi-Fi chip is used for the access point. To connect to your home network via Wi-Fi at the same time, you need an additional **compatible USB Wi-Fi adapter**. Alternatively, you can connect to your home network using an **Ethernet cable**.
2. **Access point disabled:** The built-in Wi-Fi chip can connect directly to your **home Wi-Fi network**. **No USB Wi-Fi adapter is needed.** Configuration and access then take place through your home network instead of the Autodarts setup Wi-Fi.

**Important:** Before disabling the access point, establish a working home network connection and ensure the Raspberry Pi remains accessible.

**Recommendation for less experienced users:** The easiest option is to **keep the access point enabled** and connect the Raspberry Pi to your home network using a **USB Wi-Fi adapter or an Ethernet cable**. This keeps the separate Autodarts setup Wi-Fi available for configuration and troubleshooting – even if the home network connection stops working. Disabling the access point is a convenient alternative for more experienced users who prefer not to use additional hardware.

**Recommended USB Wi-Fi adapters (only if needed, e.g. to run the access point and home Wi-Fi simultaneously)**

1. **BrosTrend AC650 Linux USB Wi-Fi Stick**
2. **AR9271 NetCard**  
   _(cheaper, but lower-quality alternative)_

What matters most is not maximum speed, but rather:

- stable connection
- low latency
- low jitter
- no connection dropouts

---

### Optional hardware: LED and switch

The system is prepared to optionally integrate an **LED** and a **switch / button**.

<p align="center">
  <img src="docs/images/Raspberry_1.jpg" alt="Autodarts Raspberry Images Preview" width="20%">
  <img src="docs/images/Raspberry_2.jpg" alt="Autodarts Raspberry Images Preview" width="20%">
  <img src="docs/images/GPIOS.jpg" alt="Autodarts Raspberry Images Preview" width="20%">
</p>

[Link to the 3D print files](https://www.thingiverse.com/thing:7315470)

**IMPORTANT INFORMATION:** Please do not install the Thinkreverse script. All of those scripts are already included in these images.

#### Safe shutdown

If the switch is pressed for more than **4 seconds**, the LED starts blinking quickly and the Raspberry Pi performs a **safe shutdown**.

This helps protect the system and the SD card.

#### Restarting the Autodarts board manager

If the switch is pressed for about **3 seconds**, the **Autodarts board manager** is restarted.

This is especially helpful if during gameplay:

- the system becomes sluggish
- darts are detected with delay
- hits are not detected reliably

In such cases, restarting the board manager is often enough without having to reboot the entire system.

---

### Web interface features

The web interface provides numerous functions for setup, diagnostics, and operation of the system.

**General features**

- easy connection to a Wi-Fi network
- since version 2.200: disable the access point in the web panel to use built-in Wi-Fi for your home network
- checking Wi-Fi/LAN connection for stability, packet loss, and speed
- direct access to the dartboard manager, even if it is not yet linked to an Autodarts account
- switching between different versions
- focusing and sharpening each individual camera in fullscreen mode for better accuracy
- and much more

---

**WLED support**

- **WLED is preinstalled**
- **Darts-Hub is currently not installed; it is not required**
- up to **3 WLED controllers** can be used with the system at the same time
- direct access to WLED lighting effects through the web interface

If WLED is used, a closed case is recommended.  
For the Winmau Plasma Light Ring, I have created a low-cost solution for this.

The download link for the WLED settings will follow soon.

<p align="center">
  <img src="docs/images/Dart_Case.jpg" alt="Autodarts Raspberry Images Preview" width="20%">
</p>

[Link to the 3D print files](https://www.thingiverse.com/thing:7315431)

**Darts-Hub**  
(What is Darts-Hub?)

- Simply put, Darts-Hub is a powerful and very well-designed graphical interface that is used, among other things, to control various other programs.
- To control LED effects, the `darts-caller` and `darts-wled` services are required. Both are systems from the same developer.
- Configuring them requires some IT knowledge.
- To make this easier, Darts-Hub provides a user interface for controlling these systems.
- However, this does not work on the Raspberry Pi 4.
- To still make LED effects available there, I created a separate interface for configuring those effects.
- Anyone using a Raspberry Pi 5 setup can install Darts-Hub later. If I find the time, I may add it directly to the Raspberry Pi 5 image in the future.

---

**Admin area**

The admin area provides additional management functions:

- updating the complete web panel
- installing the **UVC Hack**
- enabling / disabling the firewall
- additional system and administration functions

---

### Third-party software used

This project uses or references third-party software and components.  
All rights remain with the respective original authors.

- **Autodarts**  
  Repository: `https://github.com/ddhille/autodarts-releases`  
  License: **MIT License**

- **Darts Caller**  
  Repository: `https://github.com/lbormann/darts-caller`  
  Lizenz: **GNU GPL v3**  
  since 26.06.2026   
  Repository: `https://github.com/Peschi90/darts-caller`   
  Lizenz: **GNU GPL v3**   

- **Darts WLED**  
  Repository: `https://github.com/lbormann/darts-wled`  
  Lizenz: **GNU GPL v3**   
  since 26.06.2026   
  Repository: `https://github.com/Peschi90/darts-wled`   
  Lizenz: **GNU GPL v3**   

Please note that only the respective license terms of third-party software apply to those components.

---

### Copyright and usage restrictions

**Copyright (c) 2026 Peter Rottmann**

Unless otherwise stated, the following usage restrictions apply exclusively to the parts of the project created by me.

**This project is not Open Source.**  
**No use, modification, or redistribution without explicit written permission.**

**All rights reserved.**

It is not permitted to copy this software, in whole or in part,  
modify it, redistribute it, publish it, sublicense it,  
or use it commercially without my prior written consent.

This software is provided without warranty.

---
