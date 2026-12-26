# X96 Max Plus 2 — From TV Box to Desktop

**A hands-on transformation of an Android TV Box into a desktop-style Android system, documented through Linux experiments, firmware recovery, hardware modification and desktop customization.**

![HyperDroid desktop running on the X96 Max Plus 2](images/desktop/02-hyperdroid-final-setup.jpg)

## Overview

This repository documents a personal project built around an **X96 Max Plus 2** TV Box. The original idea was simple: could an inexpensive TV Box become a small computer that can be used with a monitor, keyboard and mouse?

The work evolved through several stages: inspecting the original Android installation, experimenting with Armbian and KDE Plasma, recovering Android firmware, assembling a one-off USB recovery cable, building an external cooling stand, and configuring a Windows-inspired Android desktop with Freeform windows.

This is a project log and technical record—not a claim that the author developed the third-party operating systems, launchers or utilities used in the process.

## Device and environment

| Item | Details |
|---|---|
| Device | X96 Max Plus 2 |
| SoC | Amlogic S905X3 |
| CPU architecture | ARM64 / AArch64 (as shown by the Linux boot screen) |
| RAM / storage | 4 GB RAM / 32 GB storage |
| Original Android environment | Android 9 |
| Linux experiment | Armbian (exact image/build not recorded) |
| Desktop environment tested on Linux | KDE Plasma |
| Android firmware recovery tool | Amlogic USB Burning Tool 2.1.7.0 |
| Android desktop interface | HyperDroid |
| Freeform launcher utility | Taskbar |

The Linux login screen captured during the experiment identifies Debian GNU/Linux 13 (Trixie), kernel `6.18.64-meson64`, and `aarch64`. The exact Armbian image/build used for the installation has not been retained, so it is intentionally not specified more precisely here.

## Project timeline

### 1. The idea and device acquisition

The project began after watching videos about turning old netbooks, tablets and small devices into usable computers. That prompted the question of whether a TV Box could serve as a miniature desktop computer.

After researching Linux-capable TV Box models, a second-hand X96 Max Plus 2 was purchased. The missing remote made the device more affordable and was not a problem because the intended setup would use a mouse and keyboard.

### 2. Armbian and Linux hardware experiments

Armbian was selected for the first operating-system experiment. The initial attempt to boot from an SD card did not work, so the system was eventually booted from a USB flash drive.

Once Linux was running, the device's interfaces and hardware support were explored, including:

- Wi-Fi and available wireless networks
- Bluetooth
- Ethernet
- USB ports
- SD card reader
- Audio output

KDE Plasma was then installed. Although the desktop environment could be brought up, the experience was not satisfactory: performance was slow and expected window controls and mouse-based window movement were missing or unreliable. This made the Linux desktop unsuitable for the intended use.

![Linux boot/login screen](images/linux/01-linux-login.jpg)

![Linux package installation](images/linux/02-package-installation.webp)

### 3. Returning from Linux to Android

The next direction was an Android-based desktop experience. A desktop-oriented Android ROM suitable for this particular device could not be identified, so an Android 9 tablet-oriented ROM was selected instead.

Restoring Android turned out to be one of the most difficult parts of the project. Attempts using an SD card and a USB flash drive did not succeed. A suitable USB-A to USB-A cable was not available, so a custom cable was assembled from two existing data cables: one USB-C cable and one Lightning cable.

#### One-off USB-A to USB-A recovery cable

The two donor cables were cut and their internal conductors were traced by following their physical positions through the flat cable. The conductor positions were matched to the relevant connector pins, then joined and insulated. The cable was made specifically for this recovery attempt; it is not a universal wiring recipe.

After locating and installing the required USB driver, the device appeared in **Amlogic USB Burning Tool 2.1.7.0**. The selected Android firmware was then flashed successfully, restoring the device to Android.

![Custom USB-A to USB-A cable assembled from donor data cables](images/recovery/custom-usb-a-cable.jpg)

> **Safety note:** USB-A to USB-A cables can create electrical risks if wired incorrectly. This photo documents a one-off experiment, not instructions to reproduce the cable. Do not connect an improvised cable without independently verifying its wiring and the equipment's requirements.

### 4. First Android desktop attempt: Bansify Computer

After Android was restored, **[Bansify Computer](https://github.com/Bansify/computer)** was installed to provide a desktop-like interface. It was a useful first step, but its customization limitations did not fully match the desired desktop experience.

![Bansify Computer desktop](images/android/bansify-desktop.webp)

![Bansify desktop/taskbar detail](images/android/bansify-taskbar-detail.webp)

### 5. Building an external cooling solution

The TV Box was going to be used for more demanding tasks than ordinary media playback, so its cooling arrangement was modified for the project.

A fan from an old laptop cooling pad was repurposed and wired to a USB 5 V supply. An opening was made in the underside of the TV Box casing around the existing cooling plate. The fan was positioned below the device with a small gap to allow airflow.

Four improvised support legs, made using toothpicks and hot glue, raised the TV Box above the fan. The fan receives power from the TV Box's USB port, so it starts when the TV Box is powered and stops when it is turned off.

The observed temperatures were approximately 10°C lower with the external fan in comparable use, and demanding sessions generally remained below 70°C. These are informal observations from this device, not controlled laboratory measurements.

![Underside opening and repurposed fan](images/cooling/01-open-case-and-fan.jpg)

![TV Box raised above the cooling fan](images/cooling/02-raised-tv-box.jpg)

![External fan operating beneath the TV Box](images/cooling/03-fan-powered-setup.webp)

### 6. HyperDroid and Android Freeform windows

Rather than replacing the firmware again, the next stage focused on the desktop interface. **HyperDroid** was selected for its Windows-inspired desktop layout.

A remaining limitation was that ordinary Android applications did not all open as independent desktop windows by default. Android's Freeform window support was enabled through ADB while the device was connected to a computer. The Taskbar application was then used to launch applications in Freeform mode.

This combines three separate pieces: the HyperDroid desktop interface, Android's window-management capability, and Taskbar as a way to launch apps into windows. These should not be confused with one another.

![Desktop environment with the custom cooling setup](images/desktop/01-desktop-with-cooling.webp)

![Final HyperDroid desktop setup](images/desktop/02-hyperdroid-final-setup.jpg)

## Current result

The X96 Max Plus 2 runs Android 9 with a desktop-style interface and can be operated using a monitor, keyboard and mouse. Supported applications can be opened in movable and resizable Freeform windows. The external USB-powered fan provides additional cooling during extended use.

## Repository contents

```text
.
├── README.md
├── images/
│   ├── android/
│   ├── cooling/
│   ├── desktop/
│   ├── linux/
│   └── recovery/
└── documentation/
```

The `documentation/` directory is reserved for more detailed notes as exact firmware identifiers, installation references and repeatable test results become available.

## Notes and limitations

- The exact Armbian image/build and Android ROM filename have not been confirmed.
- The custom USB cable was a one-off recovery experiment and should not be treated as a general-purpose cable design.
- Temperature comparisons are informal observations, not controlled benchmarks.
- HyperDroid, Bansify Computer, Taskbar, Armbian, Android firmware and USB Burning Tool are third-party projects/tools. Their respective authors retain ownership; consult their original repositories and licenses.

## Project motivation

This project was driven by curiosity rather than a practical need for another computer. It was an opportunity to explore the limits of inexpensive hardware, learn through troubleshooting, recover a device after an unsuccessful operating-system experiment, and combine software and physical modifications into a desktop-like system.
