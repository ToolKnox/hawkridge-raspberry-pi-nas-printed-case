# 3D Printed Raspberry Pi NAS Case with OLED Status Display

![Photo of the finished Raspberry Pi NAS: a compact printed case on its stand with a small OLED status display on the front](images/cover.jpg)

A small, quiet network storage box built around a Raspberry Pi 4 (a Pi 5 also fits) and one or two 2.5 inch SATA SSDs. Power and network enter side by side at the back through a USB-C panel socket and a Cat6 keystone jack, and every USB cable stays inside the case. A 1.3 inch OLED on the front shows the IP address, CPU, memory, disk use and a clock, and dims itself at night. There is no fan, the parts print on a 200 x 200 mm bed, and everything screws into brass heat-set inserts. The software is openmediavault on Raspberry Pi OS Lite.

Remix of [Raspberry Pi NAS](https://www.instructables.com/Raspberry-Pi-NAS/) by Frank Bernhardt, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The 4 print files are in `print-files/`. The display script `oledinfo.py` that section 9 installs is in `source/upstream/files/`, next to the other files attached to the original Instructable and the author's step photos (`source/upstream/images/`).

This case turns a Raspberry Pi and one or two 2.5 inch SATA SSDs into a quiet network storage box (NAS). Only two connectors are reachable from outside, side by side at the back: a USB-C power socket and an RJ45 network jack. Inside, a short USB-C lead feeds the Pi, a short patch cable runs to the Pi's network port, and USB-SATA adapter cables connect the drives. A 1.3 inch OLED behind the front window shows the host name and IP address, CPU load and temperature, memory, disk use and a clock, and dims itself between 22:00 and 07:00. There is no fan. The software is openmediavault running on Raspberry Pi OS Lite.

This guide is written for a **Raspberry Pi 4 Model B**. The rack also takes a Raspberry Pi 5; the differences are marked "Pi 5".

### What you need

- Every part in the Bill of Material.
- A 3D printer with at least a 200 x 200 mm bed, and about 350 g of PLA.
- A soldering iron with a heat-set insert tip, a wire stripper, metric hex keys and a multimeter.
- A computer on the same network as the NAS, with Raspberry Pi Imager and an SSH client (the `ssh` and `scp` commands are built into Windows 10/11, macOS and Linux).
- A router you can log into to look up the Pi's IP address (or a monitor and keyboard for the first boot).

#### The power supply that works

The rear power socket is a simple 2-wire USB-C socket: it passes only + and -. A USB-C charger with USB Power Delivery (PD), including the official 27 W Raspberry Pi 5 supply, waits for a signal on the extra USB-C pins before it switches on, so through this socket it gives **0 V** and the Pi never starts.

Use a plain fixed-voltage supply with its own attached USB-C cable:

- **Pi 4:** a 5.1 V 3 A Raspberry Pi 4 USB-C supply (the official Raspberry Pi 15.3 W supply or an equivalent fixed 5.1 V supply). This is the supply in the Bill of Material.
- **Pi 5:** a fixed 5 V 5 A (25 W or more) supply without USB PD. Because the Pi 5 cannot ask such a supply for its current rating, also add the line `usb_max_current_enable=1` to `/boot/firmware/config.txt`, or the Pi 5 limits its USB ports to 600 mA and the drives may drop out.

Section 5 shows how to prove with the multimeter that your supply gives 5 V through the socket before anything is connected to the Pi.

Use SSDs, not spinning 2.5 inch hard drives. All drives draw their power from the Pi's USB ports (1.2 A shared on a Pi 4), and a spinning drive can need more than that when it starts.

### 1. Test the Pi and drives on the bench first

Before you print anything, set the Pi up loosely on the desk: Pi, power supply, microSD card, one SSD on its USB-SATA cable, and a network cable to your router. If the NAS runs like this, it will run in the case.

1. Install Raspberry Pi Imager on your computer (https://www.raspberrypi.com/software/) and insert the microSD card.
2. In Imager choose your board (Raspberry Pi 4), then **Raspberry Pi OS (other) > Raspberry Pi OS Lite (64-bit)**. This is the version without a desktop. Choose the microSD card as storage.
3. In the customisation settings set a host name (for example `pinas`), a user name and a strong password, your time zone and keyboard layout, and turn on **SSH** with password login. Write the card.
4. Put the card in the Pi, connect the network cable and the SSD, and plug in the supply. Wait a few minutes.
5. Find the Pi's IP address in your router's list of connected devices. In the router, give the Pi a fixed address (a DHCP reservation): a NAS should always be reachable at the same address.
6. Log in from your computer: `ssh <user>@<ip-address>`.
7. Install all updates and reboot:

```
sudo apt-get -y update && sudo apt-get -y upgrade && sudo reboot
```

8. Log in again and install the packages the display script needs:

```
sudo apt-get -y install i2c-tools fonts-dejavu-core python3-pip python3-psutil python3-luma.oled
```

9. Run `lsblk`. The SSD should appear as `sda`. If it does not, try another USB 3 (blue) port and another adapter cable.
10. Shut down with `sudo poweroff` and unplug the supply.

### 2. Install openmediavault

You can install openmediavault now, on the bench, or after the case is finished. The installer changes the network setup, so run it with the network cable connected (not over Wi-Fi).

1. Log in over SSH and run the official install script:

```
sudo wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
```

The script installs the current openmediavault release (openmediavault 8 on Debian 13 "trixie", which current Raspberry Pi OS Lite images are based on). It takes a while and reboots the Pi at the end.

2. Open `http://<ip-address>` in a browser on your computer (http, not https).
3. Log in with the user `admin` and the password `openmediavault`, then change that password at once (user menu > Change password).
4. In openmediavault, wipe the SSD, create a file system on it, mount it, and create a shared folder and an SMB share. The openmediavault documentation (https://docs.openmediavault.org) explains each step.

### 3. Print the parts

| Part | Supports | Approx. time | Notes |
|---|---|---|---|
| Raspberry Pi NAS - Enclosure | yes, everywhere, organic if your slicer has it | 15 h | Supports are needed under the rear connector openings and the front display window. |
| Raspberry Pi NAS - Rack | no | 3.5 h | |
| Raspberry Pi NAS - Lid | no | 6 h | Print with the outer side on the bed so it gets the same texture as the enclosure. |
| Raspberry Pi NAS - Stand | no | 5 h | Optional; holds the case upright. |

Total print time is about 29 hours. PLA in any colour works. Remove all supports from the enclosure carefully, especially in the display window and the two rear openings.

### 4. Set the inserts and mount the devices on the rack

1. Heat the soldering iron with the insert tip to about 220 to 240 C for PLA.
2. Press the four **M2.5 inserts** into the four Raspberry Pi mounting holes of the rack (3.5 mm holes). Keep each insert vertical and stop when it is flush with the surface.
3. Fix each SSD to the rack with four **M3 x 5** screws into the drive's own threaded holes. Mount the drives first: once the Pi is on the rack you cannot reach the screws of the lower drive.
4. Fix the Raspberry Pi to the rack with four **M2.5 x 6** screws.
5. Connect each SSD to a blue USB 3 port of the Pi with its USB-SATA cable. Lay the cables so they do not press on the Pi.

If you change a drive later, you take the rack out of the case and the Pi off the rack.

### 5. Prepare the enclosure and the power lead

1. Press six **M3 inserts** into the six bosses on the floor of the enclosure (4.1 mm holes) and four more into the four lid mounting points. That is 10 M3 inserts in total.
2. Strip and tin the two wires of the **USB-C panel socket** if they are not already.
3. From the outside, push both wires through the lower rear opening (a slot of about 14 x 5.5 mm below the keystone opening) and press the socket's rubber body firmly into the slot until its flange sits against the case.
4. Slide the plastic housing of the **solderable USB-C plug** over the two wires first. Then solder the **red wire to the V (VBUS) pin** and the **black wire to the G (GND) pin** of the plug. The pin marking differs between plug makers: check the marks on your plug.
5. **Check the supply now.** Plug your power supply into the rear socket and the supply into the wall. Set the multimeter to DC volts and touch the red probe to the V pin and the black probe to the G pin of the plug.
   - About 5.0 to 5.2 V: correct, the supply works with this socket.
   - 0 V: the supply is a USB PD or "smart" charger that waits for USB-C signalling. Use a plain fixed 5 V supply instead (see "The power supply that works").
   - About -5 V: the wires are swapped. Re-solder them.
6. Unplug the supply. Slide the housing over the plug and close it. A drop of hot glue inside the housing holds the parts together well.
7. Fit the **OLED display** in its holder behind the front window. The display is fragile: do not press on the glass and never bend the module. Bend the enclosure wall slightly instead. The side with the four header pins goes up. Set the bottom edge into the holder first, then let the top edge snap behind the two brackets.

### 6. Install the rack

1. Set the rack with the Pi and drives into the enclosure and fix it with six **M3 x 5** screws into the floor inserts. A magnetic hex driver helps, because the space behind the rack is tight.
2. Plug the USB-C power plug into the Pi's power socket.

### 7. Make the network lead

The keystone jack makes the network port reachable from outside, and it lets you change between a Pi 4 and a Pi 5 later without a new case.

1. Cut a piece about 25 cm long off one end of the Cat6 patch cable, keeping the plug end.
2. Strip about 3 cm of the outer jacket from the cut end. Fold the foil or braid shield back and twist it around the cable, and remove any plastic film around the wire pairs.
3. Feed the wires through the keystone's wire frame following the colour label on the jack (T568B is the usual scheme; use the same scheme for all eight wires): the wires for pins 1, 2, 3 and 6 on one side and 4, 5, 7 and 8 on the other, as the jack shows.
4. Push the wires into their slots in the frame and cut them off flush with the side cutter.
5. Press the frame onto the contacts and close the two metal halves of the jack until they click.
6. Put a cable tie around the cable and the jack's tail for strain relief.
7. Fit the jack into the rear panel: hook it in at the top first, then swing it down until the plastic catch clicks.
8. Plug the patch cable plug into the Pi's network port.
9. Connect a network cable from your router to the jack and the supply to the power socket, and check that the NAS appears on the network again. Unplug the supply before the next step.

### 8. Connect the display

The OLED has four pins. Connect them to the Pi's 40-pin header with four female-female jumper wires at least 20 cm long. The numbers below are physical **pin numbers** on the header (pin 1 is the inner-row corner pin at the microSD card end of the header), not GPIO numbers. Run `pinout` on the Pi if you are not sure.

| Pi header pin | OLED pin |
|---|---|
| 1 (3.3 V) | VCC |
| 3 (SDA) | SDA |
| 5 (SCL) | SCK / SCL |
| 9 (GND) | GND |

The order of the four pins on the OLED differs between makers (some start with GND, some with VCC). Read the labels on your display and wire by name, not by position.

If you can crimp, you can make a neater cable with Dupont housings: a 4-way housing on the display end and a 5-way housing on the Pi end that covers pins 1 to 9 of one header row.

### 9. Install the display script

The display script is `oledinfo.py` by the original designer (version 1.0.4, with fixes for Debian 13 "trixie" and Python 3.13). It is in this repository, in the folder `source/upstream/files`. It rotates through screens every 10 seconds: the openmediavault logo (once openmediavault is installed), host name and IP address, CPU, memory, each openmediavault disk, and a clock. It lowers the display brightness from 22:00 to 07:00.

1. Enable I2C: run `sudo raspi-config`, go to **Interface Options > I2C**, choose **Yes**, then **Finish**.
2. Run `sudo i2cdetect -y 1`. The table should show `3c`. If it does not, check the four wires against the table in section 8.
3. Copy the script to the Pi from your computer (replace the user and address with yours):

```
scp oledinfo.py <user>@<ip-address>:/home/<user>/
```

4. On the Pi, move it into place and make it executable:

```
sudo mv /home/<user>/oledinfo.py /usr/local/bin/
sudo chown 0:0 /usr/local/bin/oledinfo.py && sudo chmod 755 /usr/local/bin/oledinfo.py
```

5. Test it with `/usr/local/bin/oledinfo.py`. The display should start showing screens. Stop it with Ctrl+C.
6. Start it at every boot: run `sudo crontab -e` and add this line at the end:

```
@reboot /usr/bin/python3 /usr/local/bin/oledinfo.py
```

7. Reboot with `sudo reboot` and check that the display comes on by itself.

### 10. Close the case

1. Fix the side lid to the enclosure with four **M3 x 6 countersunk** screws into the lid inserts.
2. Stand the case in the optional stand.
3. Connect the network cable and the power supply. The display shows the IP address after about a minute.

### Troubleshooting

| Problem | Check |
|---|---|
| Nothing happens at power-on | Measure 5 V at the inner plug (section 5). 0 V means a USB PD supply: use a fixed 5 V supply. |
| Pi 5 starts but drives drop out | Add `usb_max_current_enable=1` to `/boot/firmware/config.txt` and use a 5 V 5 A supply. |
| Drive not listed by `lsblk` | Use a blue USB 3 port, try the other adapter cable, use an SSD (not a spinning drive). |
| `i2cdetect` shows no `3c` | I2C not enabled, or SDA/SCK swapped, or VCC/GND swapped. Wire by the labels on the display. |
| Script error about `sh1106` or `luma` | Install `python3-luma.oled` (section 1, step 8). |
| Display shows nothing after reboot | Check the `@reboot` line in `sudo crontab -l`. |
| No openmediavault logo on the display | The logo appears only after openmediavault is installed. |
| Web interface does not open | Use `http://`, not `https://`, and the Pi's current IP address. |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-raspberry-pi-nas-printed-case/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=raspberry-pi-nas-printed-case)
- [Bill of Material (PDF)](docs/3D%20Printed%20Raspberry%20Pi%20NAS%20Case%20with%20OLED%20Status%20Display%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/3D%20Printed%20Raspberry%20Pi%20NAS%20Case%20with%20OLED%20Status%20Display%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 4 print files (STL) this build uses: enclosure, rack, lid and stand, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2024-04-01`): the 4 STL files and the display script `oledinfo.py` (version 1.0.4) in `files/`, and the author's step photos in `images/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Frank Bernhardt, Raspberry Pi NAS - https://www.instructables.com/Raspberry-Pi-NAS/ (Instructable `Instructable, published 2024-04-01`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, the display script `oledinfo.py` and the photos were published by Frank Bernhardt under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: a new build guide (a bench test of the Pi and drives first, Raspberry Pi OS Lite and openmediavault 8, print settings, insert and assembly order, the keystone network lead, OLED wiring, a multimeter check that the chosen supply gives 5 V through the 2-wire panel socket, display autostart and troubleshooting), a named power supply that works with the socket, and a Bill of Material with US-available parts and one row per screw size. Print files and display script unchanged.
