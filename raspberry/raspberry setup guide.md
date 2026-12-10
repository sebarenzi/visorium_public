# Visorium Edge — Raspberry Pi Setup Guide

Step-by-step guide to flash the Visorium Edge image onto an SD card / USB drive, boot a Raspberry Pi with it, and connect it to the store's WiFi so it starts playing content.

---

## What you need

| Item | Notes |
|---|---|
| Raspberry Pi | Pi 5 recommended (Pi 4, 3B+ and Zero 2 W also supported). |
| Storage | microSD card or USB drive, **16 GB or more**. Everything on it will be erased. |
| Power supply | Official supply for your Pi model (27 W USB‑C for Pi 5). |
| Screen + HDMI cable | Micro‑HDMI on Pi 4 / Pi 5. |
| A Windows / macOS / Linux computer | To write the image. |
| Visorium Edge image | `visorium-edge - v1.1.2022.zip` (or the latest version you were given). **Do not unzip it** — Imager reads the `.zip` directly. |
| Raspberry Pi Imager | Download from <https://www.raspberrypi.com/software/> (this guide uses v2.0.12). |
| A phone or laptop with WiFi | To configure the device's network once it boots. |
| The store's WiFi name and password | 2.4 GHz is preferred (see [Troubleshooting](#troubleshooting)). |

---

## Part 1 — Write the image

### Step 1. Select the device

Open **Raspberry Pi Imager**, select your Raspberry Pi model (e.g. **Raspberry Pi 5**) and click **NEXT**.

<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/01-imager-device.png" alt="Select your Raspberry Pi device" width="70%" />


### Step 2. Select the operating system

Scroll to the bottom of the list and choose **Use custom** — *Select a custom .img from your computer*. Browse to the Visorium Edge `.zip` file and open it. Click **NEXT**.

![Choose operating system → Use custom](<../images/raspberry setup guide/02-imager-os-custom.png>)
<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/02-imager-os-custom.png" alt="Choose operating system → Use custom" width="70%" />

> If the file picker doesn't show the `.zip`, change the file type filter to *All files*.

### Step 3. Select the storage device

Insert the SD card / USB drive and select it from the list. Click **NEXT**.

![Select your storage device](<../images/raspberry setup guide/03-imager-storage.png>)
<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/03-imager-storage.png" alt="Select your storage device" width="70%" />

> ⚠️ **Check the size carefully.** In this example the target is the **63.8 GB "Mass Storage Device"**, *not* the 2 TB external disk. Keep **Exclude system drives** checked. If you are unsure which one it is, unplug the card, see which entry disappears, and plug it back in.

### Step 4. Customisation — skip it

If Imager offers to apply OS customisation settings (hostname, user, WiFi, SSH…), **choose No / skip it**. The Visorium image is already configured, and the WiFi is set up later from the device's own configuration page.

### Step 5. Review and write

Check the summary — Device, Operating system and Storage — and click **WRITE**.

![Write image summary](<../images/raspberry setup guide/04-imager-summary.png>)
<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/04-imager-summary.png" alt="Write image summary" width="70%" />

Imager warns that **all data on the selected drive will be erased**. Confirm the drive name is right, then click **I UNDERSTAND, ERASE AND WRITE**. Windows may ask for administrator permission.

![Erase confirmation](<../images/raspberry setup guide/05-imager-erase-confirm.png>)
<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/05-imager-erase-confirm.png" alt="Erase confirmation" width="70%" />

### Step 6. Wait for it to finish

Writing and verifying take several minutes (the speed depends on the card). **Do not unplug the drive** while it is in progress.

![Writing in progress](<../images/raspberry setup guide/06-imager-writing.png>)
<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/06-imager-writing.png" alt="Writing in progress" width="70%" />

### Step 7. Remove the drive

When you see **Write complete!**, the drive has been ejected automatically. Remove it and click **FINISH**.

![Write complete](<../images/raspberry setup guide/07-imager-done.png>)
<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/07-imager-done.png" alt="Write complete" width="70%" />

> To prepare several devices, click **WRITE ANOTHER** and repeat from Step 3 with the next card. Every device generates its own ID and hotspot name on first boot, so the same image can be used on all of them.

---

## Part 2 — First boot

### Step 8. Connect and power on

1. Insert the SD card (or plug in the USB drive) into the Raspberry Pi.
2. Connect the screen via HDMI (on Pi 4 / Pi 5 use the port **HDMI0**, closest to the USB‑C power port).
3. *(Optional)* Connect an Ethernet cable — if the network has internet, the device goes online with no further setup and you can skip to [Step 11](#step-11-register-the-device-in-the-visorium-portal).
4. Connect the power supply. The Pi turns on by itself.
5. Wait **about 1 minute** for the system to start.

### Step 9. The setup screen

If the device has no internet connection (and no content saved yet), Visorium Edge shows this screen full-screen:

![This device has no internet connection](<../images/raspberry setup guide/08-edge-no-internet-hotspot.png>)
<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/raspberry setup guide/08-edge-no-internet-hotspot.png" alt="This device has no internet connection" width="70%" />

Each device creates its own WiFi hotspot called **`VisoriumEdgeXXXX`**, where `XXXX` is a code unique to that device (in the example, `VisoriumEdge3F2A`). The screen shows the exact name for that device.

---

## Part 3 — Connect the device to the internet

### Step 10. Configure the WiFi from your phone

1. **Join the device's hotspot.** Either scan the **left QR code** (*Scan to join the WiFi*) with the phone camera, or connect manually:
   - Network: **`VisoriumEdgeXXXX`** (as shown on screen)
   - Password: **`visoriumedge`**

   > Your phone may warn that *"this network has no internet access"*. That's expected — choose **Stay connected / Keep**.

2. **Open the settings page.** Scan the **right QR code** (*Scan to open the settings*) or browse to **<http://192.168.10.1:2022>**.

   > Use `http://`, not `https://`. If the page doesn't load, turn off mobile data for a moment so the phone doesn't try to reach it through the cellular network.

3. **Choose the store's WiFi.** Pick the network from the list, type its password and tap **Connect**.
   The hotspot drops for a few seconds while the device switches channels. Your phone normally reconnects on its own; if not, reconnect to `VisoriumEdgeXXXX` manually and reload the page.

4. **Check the result.** The page should show **Internet: Connected**.

5. **Set the time zone** of the store on the same page.

6. **Restart** the device with the **Restart** button on the page (required for the player to use the new time zone).

The WiFi is saved on the device and it reconnects automatically on every boot. The hotspot stays available at all times, so you can come back to the settings page whenever you need to change the network.

### Step 11. Register the device in the Visorium portal

Once the device is online, it checks in with the Visorium server:

- **Already registered** → the setup screen closes and playback starts. You are done. 🎉
- **Not registered yet** → the screen shows the device's **Hardware Id** with instructions to register it. Add that Hardware Id in the **Visorium portal**, assign the device to its Store, and wait — the device checks again about every 60 seconds and starts playing automatically once it is registered.

---

## Alternative setup screen (no hotspot)

On hardware whose WiFi chip can't run a hotspot (or if the hotspot is disabled), the setup screen only shows:

![No internet, no hotspot](<../images/raspberry setup guide/09-edge-no-internet-no-hotspot.png>)

In that case, connect the device to the internet in one of these ways:

- Plug in an **Ethernet cable**, or
- Connect a **keyboard and mouse**, exit the full-screen view and join the WiFi from the desktop's network icon (top-right corner).

Then continue with [Step 11](#step-11-register-the-device-in-the-visorium-portal).

---

## Quick reference

| | |
|---|---|
| Hotspot name | `VisoriumEdgeXXXX` (unique per device, shown on screen) |
| Hotspot password | `visoriumedge` |
| Settings page | <http://192.168.10.1:2022> |
| What you can configure | WiFi network · Time zone · Restart |
| Time to boot | ~1 minute |
| Re-check interval when not registered | ~60 seconds |

---

## Troubleshooting

| Problem | What to do |
|---|---|
| **I can't see the `VisoriumEdgeXXXX` network** | Wait a full minute after power-on. Make sure your phone is close to the device. Restart the device (unplug and plug the power back in). |
| **The hotspot disappears after choosing a 5 GHz network** | The device uses one radio for both the hotspot and the internet, so they share a channel. 5 GHz DFS channels (52–144) can't host the hotspot. Prefer a **2.4 GHz** network, or a 5 GHz network on channels 36–48 / 149–165. |
| **Connection to the store WiFi fails** | Double-check the password (it is case-sensitive). **WPA3-only** networks are not supported — mixed WPA2/WPA3 networks are fine. Networks with a captive portal (login page) won't work. |
| **The settings page doesn't open** | Make sure you are still connected to `VisoriumEdgeXXXX`, use `http://192.168.10.1:2022` (not https), and temporarily disable mobile data / VPN on the phone. |
| **"Connected" but the screen says the device isn't registered** | The network is fine — register the Hardware Id shown on screen in the Visorium portal (Step 11). |
| **Content plays at the wrong time** | Set the correct time zone on the settings page and **restart** the device. |
| **Black screen / no image** | Check the HDMI cable is in HDMI0 and the screen is on the correct input; plug the screen in *before* powering the Pi. |
| **Device lost internet** | It keeps playing the content it already downloaded. Reconfigure the WiFi from the hotspot whenever convenient. |
| **Imager fails while writing or verifying** | Try another card or card reader; cheap/old cards fail often. Re-download the image if the error repeats. |

---

## Security note

The hotspot password is the same on every device and the settings page has no additional login: anyone who knows it and is physically near a device can change its network. Keep the password internal to installers.
