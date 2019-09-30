## Table of Contents
#### [WiFi Troubleshooting](https://github.com/monome/docs/wiki/norns:-distilled-help#wifi-troubleshooting)
#### [Adding/Updating Apps](https://github.com/monome/docs/wiki/norns:-distilled-help#how-do-i-addupdate-apps-on-my-norns)
#### [Other Tidbits](https://github.com/monome/docs/wiki/norns:-distilled-help#currently-uncategorized-tidbits)

## WiFi Troubleshooting
_nb. if you are not actively using the wifi nub, it's best not to keep it plugged in. it uses a lot of power, draining both battery and system resources._

If you are consistently unable to connect your norns to wifi through the ['Connect' steps outlined here](https://monome.org/docs/norns/#connect), please perform the following steps:

1. Try plugging the wifi nub into a different USB slot on norns and perform a standard reboot.

2. Plug the wifi nub into a non-norns computer (laptop/desktop | MacOS/Windows/Linux) and confirm that the nub functions as expected.
- if your nub is defective, please email help@monome.org for a replacement
- if you have lost your nub, you can purchase a new one [here](https://www.amazon.com/150Mbps-Adapter-LOTEKOO-Wireless-Raspberry/dp/B06Y2HKT75/ref=pd_sbs_147_28?_encoding=UTF8&pd_rd_i=B06Y2HKT75&pd_rd_r=36242006-c576-11e8-a606-db11b044450e&pd_rd_w=5lyNC&pd_rd_wg=ZzAMD&pf_rd_i=desktop-dp-sims&pf_rd_m=ATVPDKIKX0DER&pf_rd_p=53dead45-2b3d-4b73-bafb-fe26a7f14aac&pf_rd_r=24C4PSVWK71S15YGJS6D&pf_rd_s=desktop-dp-sims&pf_rd_t=40701&psc=1&refRID=24C4PSVWK71S15YGJS6D) or email help@monome.org for a $10 (shipping incl.) replacement

3. If you are prompted to update the nub's drivers, please do so. Even if there are no updates available, sometimes the simple task of searching for an update resolves connectivity issues. When this process completes, plug the nub back into norns.

4. If norns is still unable to connect to wifi, connect the power cable to your non-norns computer and follow the `USB-UART` steps outlined [here](https://monome.org/docs/norns/#other-access). Once you perform this serial login, try running `nmtui` for a graphical interface of the wifi utilities, which may have better luck connecting to a network.

5. If you are still unable to connect, please email help@monome.org with the following information:
- whether your nub was able to successfully connect with a non-norns computer
- screenshots of the terminal screens in step 4
- your router config (WPA, WEP, etc)

## How do I add/update apps on my norns?

### How do I find apps for my norns?
Browse the [Library](https://llllllll.co/c/library) for any projects tagged `norns`. Applications for norns are built and maintained through the lines community, so any questions/trouble with a specific project should be directed to its dedicated thread.

### How do I install/update an app onto my norns?
1. Download the app you wish to install onto your computer by visiting the app's Library page and clicking the hyperlink under `Download`. Alternatively, you can visit the project's GitHub page and click the green `Clone or download` button, then select `Download ZIP`.

2. Locate (and un-zip) the folder and remove the `-master` from it's name. eg. If you download [Reels](https://llllllll.co/t/reels/21030), the folder will be named `reels-master`. Please rename it to `reels`. do this for any application you download.

3. Connect your norns to the same wifi network as your computer or [turn norns into a hotspot](https://monome.org/docs/norns/#connect). [Having wifi trouble?](https://github.com/monome/docs/wiki/norns:-distilled-help#wifi-troubleshooting)

4. Sharing files between norns and your computer is best achieved through SFTP. See [this guide](https://monome.org/docs/norns/sftp/) for a full walkthrough.

5. Once you connect your norns to your computer through SFTP, expand the `dust` folder and drag the folder you renamed in step 2 right over the `code` folder in Cyberduck:
<p align = "center"><img src="https://github.com/monome/docs/blob/master/docs/norns/image/sftp_drag.png" width="600" class="center"></p>

If you a previously-installed version of the same app on your norns, Cyberduck will ask if you'd like to Overwrite. if you wish to replace the version on your norns with this new version, select Continue:
<p align = "center"><img src="https://github.com/monome/docs/blob/master/docs/norns/image/sftp_overwrite.png" width="600"></p>

6. You should now be able to load the app directly from the norns UI.

## Currently Uncategorized Tidbits

- imported audio must be 48khz, bit depth is irrelevant

- line noise while usb charge + audio input are both coming from the same laptop (ground loop) can be defeated with [an isolator](https://llllllll.co/t/external-grid-power-ext5v-alternative/3260).

- if a connected MIDI controller is not functioning as expected, it may be due to a known limitation in scripts that do not explicitly allow for MIDI control from channels other than channel 1. either reassign your MIDI controller to channel 1 or insert this [bit of code](https://llllllll.co/t/norns-scripting-best-practices/23606/2) into a script.

- if a renamed script throws a `file not found` error in maiden, it is likely because the system has not registered the name change (even though you see the new name in the UI). perform a hard refresh on your browser.

- norns is not able to send MIDI to a VST or DAW directly over USB. you will need either two USB MIDI dongles or [2host](https://llllllll.co/t/2host-a-diy-usbmidi-host-to-host-adapter/23472).

- all grid editions will work with norns, but some apps may be coded for varibright levels that your hardware may not support.

- norns does not have built-in bluetooth + the OS is not designed to take advantage of bluetooth.