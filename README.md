# HX-C149HAX01.1 14.5" Ultra-Wide Touch Display Setup

## Raspberry Pi 4B and Raspberry Pi 5

**OS:** Raspberry Pi OS / Debian Trixie with Wayland desktop

This guide documents the setup for the HX-C149HAX01.1 14.5" ultra-wide touch display on both the Raspberry Pi 4 Model B and Raspberry Pi 5.

Start from a fresh Raspberry Pi OS Trixie desktop image. In Raspberry Pi Imager, choose **Raspberry Pi OS (64-bit)** and enable SSH in the OS customisation settings before you write the card.

| | |
| --- | --- |
| Model | HX-C149HAX01.1 |
| Size | 14.5 inch, 32:9 |
| Resolution | 2560×720 at 60 Hz |
| Panel | IPS TFT-LCD, 8-bit, 16.7 million colours |
| Touch | In-cell 10-point capacitive, over USB |
| Video | Mini HDMI on the display, micro HDMI on the Pi |
| Audio | Dual built-in stereo speakers, from HDMI audio |

---

## 1. Physical Connection

![Raspberry Pi 4 and Raspberry Pi 5 connected to the HX-C149HAX01.1 panel](images/RPi4-RPi5-Connections.png)

The top photo is the Raspberry Pi 4 on the black panel. The bottom photo is the Raspberry Pi 5 on the silver panel.

On both boards, plug the HDMI cable into **HDMI0**. That is the micro HDMI socket next to the USB-C power socket. The other end goes to the Mini HDMI socket on the panel.

Connect a USB cable from a USB port on the Raspberry Pi to the USB-C port on the panel. That cable powers the panel and carries touch. The lower photo already shows this cable on the Raspberry Pi 5. The upper photo shows the HDMI cable only, so add the same USB cable on the Raspberry Pi 4.

The Raspberry Pi 4 shares 1.2 A across all of its USB ports, and a higher-current supply does not raise that limit. See the Raspberry Pi [USB power limits](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#maximum-power-output). Similar 14.5-inch 2560×720 panels are often rated at about 3–5 W, and some of these monitors specify 5 V at 2 A so the picture does not flicker. That load is close to, or above, what the Pi 4 USB ports can provide, especially if a keyboard or mouse is also connected. If the panel flickers, touch drops out, or the Pi shows an undervoltage warning, connect the panel through a powered USB hub. The hub supplies the panel current, and the USB connection still carries touch back to the Pi.

Plug the Raspberry Pi power supply into the USB-C power socket. Use a true 5.1 V 5 A USB-C PD supply. The panel takes its power from a USB port on the Pi, so the supply has to cover the board and the panel. Raspberry Pi lists the recommended supplies, and the USB current each board can provide, on its [power supply page](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply).

Connect the cables with the Pi powered off, then apply power.

On Raspberry Pi OS Trixie, HDMI should come up by default at 2560×720. No display settings are required. When the USB cable is plugged in, touch should work with no further configuration. This has been tested on Trixie only.

---

## 2. SSH Into the Raspberry Pi

SSH into the device after it has booted.

From Windows Terminal, press **Win+X**, then **I**, and run:

```powershell
ssh pi@raspberrypi.local
```

Replace `pi` with the username set in Raspberry Pi Imager. If `raspberrypi.local` does not resolve, use the Pi's IP address:

```powershell
ssh pi@<pi-address>
```

From a terminal on the Pi itself:

```bash
ssh pi@<pi-address>
```

Replace `<pi-address>` with the hostname or IP address of the Raspberry Pi.

---

## 3. Enable VNC

SSH back into the Raspberry Pi and run:

```bash
sudo raspi-config
```

Navigate to:

```text
Interface Options
VNC
Yes
Finish
```

Then reboot:

```bash
sudo reboot
```

On Trixie with Wayland, this enables the Wayland-compatible VNC service.

You should then be able to connect to the Raspberry Pi using VNC.
