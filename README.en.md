# pomera-dm250-image (Debian 13 SD card image for the Pomera DM250)

**📖 Manual (free PDF, about 55 MB, Japanese only): [pomera-dm250-book](https://github.com/yasoteien/pomera-dm250-book/releases/latest)**. It covers SD card setup, writing, MIDI, games and the kernel.

An SD card image that runs Debian 13 (trixie) on the King Jim Pomera DM250 (Japanese model). Write it to an SD card, insert the card, and power on.

The Japanese README ([README.md](README.md)) is the authoritative version.

- Contents: Debian 13 (trixie, armhf), a self-built Linux kernel 7.3.11 (Linux 7.3, a longterm (LTS) series, plus DM250 patches) and U-Boot, Japanese display and input (ja_JP.UTF-8, Japanese fonts, Mozc, the DM250 JIS keyboard layout; Hankaku/Zenkaku and Ctrl+Space toggle input in both X and the console), XFCE, FDTP 1.23 (a writing tool, with the recommended settings applied), and pomera-stock (runs the DM250's own editor and ATOK from the Debian console; no stock files are included).
- Extras: `rmp-jukebox` (a player for MIDI/RCP songs on an external USB MIDI sound module, with video in RMP songs) and `tenmaho2`/`tenmaho3`/`tenmaho4`/`tenmaho5`/`tenmaho6` (prototype games). They are only in this SD image (see "Extras").
- **For the Japanese DM250 only.** Do not use it on the DM250US or the DM200.
- By default, nothing is written to the internal memory (eMMC); only when you make it read-write is the documents area written to (see "Making the internal documents read-write" below). Remove the SD card and the DM250 boots its stock software.
- This is a test release. Read the disclaimer below first.

Version: 2027.01.01 (Release: https://github.com/yasoteien/pomera-dm250-image/releases/tag/v2027.01.01 )

Booting and the main features were checked on a DM250 with a test image (see [CHANGELOG.md](CHANGELOG.md) for what was checked).

## Disclaimer

- This is a test release, provided without any warranty of function, quality, or fitness for a purpose. Use it at your own risk.
- I (yasoteien) am not liable for any problem or loss to your Pomera, SD card, or data caused by using it.
- This is unofficial and has no relation to King Jim, nor to the DM250 Debian 13 image published by ichinomoto on ekesete.net (https://www.ekesete.net/log/?p=9565). Please do not contact them about it.

## What you need

- **A microSD card of 8 GB or larger** (a 4 GB card is too small). Writing the image erases the whole card.
- A PC that can write SD cards (Windows, macOS, or Linux).
- `pomera-dm250-trixie-2027.01.01.img.xz` and `SHA256SUMS` from the Release.

## Verify the download (sha256)

`SHA256SUMS` has two lines: the `.img.xz` you download and the `.img` inside it. Make sure the hash of your `.img.xz` matches the `.img.xz` line.

- Windows (PowerShell): `Get-FileHash .\pomera-dm250-trixie-2027.01.01.img.xz -Algorithm SHA256`
- macOS: `shasum -a 256 -c --ignore-missing SHA256SUMS`
- Linux: `sha256sum -c --ignore-missing SHA256SUMS`

(`--ignore-missing` skips the `.img` line, since you do not have that file.) The values for this version:

```
a7583ac7985fcc4fa0a574229d2cd234f03bd2a5019bf585b3b225c1c386d2f7  pomera-dm250-trixie-2027.01.01.img.xz
04ec01dbcfd2fc929d5e80468d3be78e6d2e5160e3ee6bc0fb0732e2ce6116a0  pomera-dm250-trixie-2027.01.01.img
```

## Writing the SD card

### Easiest (Windows, macOS, Linux): Raspberry Pi Imager

Raspberry Pi Imager (https://www.raspberrypi.com/software/) writes the `.img.xz` directly, without unpacking it.

1. Install and open Raspberry Pi Imager.
2. You do not need to choose a device ("No filtering" is fine).
3. Under "Choose OS", pick **"Use custom"** at the bottom of the list and select `pomera-dm250-trixie-2027.01.01.img.xz`.
4. Under "Choose storage", pick the SD card. **Check the size and name so that you do not pick another disk.**
5. If asked about OS customisation, answer **"No"** (this image asks for a user name and password on its first boot).
6. When writing and verifying are done, eject the card.

### Linux with dd

```
lsblk                          # find the SD card (e.g. /dev/sdX) by its size
xz -dc pomera-dm250-trixie-2027.01.01.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

### macOS with dd

Install `xz` with Homebrew or similar (`brew install xz`).

```
diskutil list                  # find the SD card (e.g. /dev/diskN) by its size
diskutil unmountDisk /dev/diskN
xz -dc pomera-dm250-trixie-2027.01.01.img.xz | sudo dd of=/dev/rdiskN bs=4m conv=fsync
diskutil eject /dev/diskN
```

**Warning: if `of=` points to the wrong disk, that disk (even your PC's internal disk) is wiped.** Never type `sdX` or `diskN` literally; replace them with your own SD card. If in doubt, use Raspberry Pi Imager.

## First boot

Insert the card into the DM250 and power on.

1. It boots with its own U-Boot. On the first boot **`/` grows to fill the SD card and a 1 GiB swap partition is made at the end** (only for the hibernation image; the everyday swap is a 384 MB compressed-memory zram). This can take some tens of seconds.
2. A Japanese screen asks for:
   - a user name and password (**there is no shared default password**; only the one you set here works; see "Password and root" below),
   - whether to connect to Wi-Fi (nmtui opens; see "Known issues").
3. The internal memory, the stock dictionaries and the stock editor are set up automatically (about 6 minutes). Do not power off until it finishes.
4. Then the login prompt appears. After logging in, `pomera` opens the stock editor, `fdtp` starts FDTP, `startx` starts XFCE, and `pometerm` starts the Japanese terminal (`startx` does not work inside `fbterm`; `exit` it first).

Right after the first login, a USB audio message (`usb_set_interface failed (-110)`) may appear on the screen. Sound still works.

Do the first boot on a Wi-Fi network you trust and choose a strong password. Afterwards, connect the cable and update first (see "Updates").

### Internal memory and the built-in dictionary (Japanese DM250 only)

After the user is made on the first boot, the documents in the internal memory are mounted **read-only**, and the built-in dictionary and ATOK proper nouns are imported into Mozc (automatically, without asking). This is done only after confirming that the machine is a Japanese DM250; otherwise nothing is done and a notice appears at login.

- After the import, the SD card holds a copy of the ATOK proper nouns (in the Mozc dictionary). **Do not give copies of that SD card to others.**
- By default, nothing is written to the internal memory.

If this cannot be set up automatically, a notice appears at login. You can then set it up with `sudo fdtp-pomera-setup`; press Enter to take the default answer to each question (the defaults are this image's recommended settings).

#### Making the internal documents read-write

They are read-only by default. Made read-write, documents edited in Debian can be opened in the stock software. To switch, run the command below while no application has a file in the internal memory open. It takes effect at once and stays so on later boots.

```
sudo sh /usr/share/fdtp/pomera/pomera_mount_internal.sh persist rw
```

- If the power goes off or the DM250 freezes while a file is being written, that file can be damaged. Back up important documents first.
- Only when the boot finds the mark of an unfinished earlier write is `fsck.fat -n` run. Nothing is repaired automatically. If a problem is found, the documents are mounted read-only and a notice appears at login.

To go back to read-only, run the command below, again while no file in the internal memory is open.

```
sudo sh /usr/share/fdtp/pomera/pomera_mount_internal.sh persist
```

`sudo fdtp-pomera-setup` can change this too, but it also asks about Wi-Fi power saving, the dictionaries and other settings, and a wrong answer changes them from the initial state. To change only the internal memory, use the commands above.

## Tips

### Power button, lid and hibernation

- **A short press of the power button, or closing the lid, suspends the DM250.** Press the power button or open the lid to resume. The battery still drains slowly while suspended.
- **Holding the power button forces the power off (emergencies only).** Unsaved documents are lost, and files can be damaged. Normally power off with `sudo poweroff` or from the XFCE log-out dialog.
- **Hibernate from the XFCE log-out dialog or with `systemctl hibernate`.** The memory is written to the swap at the end of the SD card and the power goes off; powering on restores the session. Use it to pause your work without draining the battery.
- When memory is almost full, hibernation can fail. The power then stays on and you return to where you were.

### Muhenkan key combinations

The DM250 keyboard has no PageUp, PageDown, Home or End keys. Hold the Muhenkan key and press:

| Keys | Action |
|---|---|
| Muhenkan + Up | PageUp |
| Muhenkan + Down | PageDown |
| Muhenkan + Left | Home |
| Muhenkan + Right | End |
| Muhenkan + F1 | Dim the screen |
| Muhenkan + F2 | Brighten the screen |

Pressed alone, Muhenkan types Muhenkan (on the 2026.12.12 image, after updating to pomera-kernel 2026.12.12.1 with `sudo apt update && sudo apt upgrade`).

### GPU suspend and the battery

From 2026.12.12.1, the GPU waits 15 minutes instead of 0.2 seconds before it suspends. This keeps FDTP from stalling after a key press, but uses more battery. Debian on the DM250 already uses more battery than the stock software, so if battery life matters more, go back to 0.2 seconds with the command below and reboot.

```
sudo rm /etc/udev/rules.d/91-pomera-gpu.rules
```

To set 15 minutes again (also on 2026.12.12), run the command below and reboot.

```
echo 'ACTION=="bind", SUBSYSTEM=="platform", KERNEL=="10090000.gpu", ATTR{power/autosuspend_delay_ms}="900000"' | sudo tee /etc/udev/rules.d/91-pomera-gpu.rules
```

### Memory and swap

The DM250 has 1 GB of RAM. The everyday swap is zram (384 MB, lzo-rle), which compresses part of the memory; in effect it adds roughly 200 MB of memory.

- Swap on the SD card was extremely slow and could freeze the machine when memory ran out. With zram, the machine does not slow down badly when memory runs short.
- If memory still runs out, an application is closed instead of the machine freezing.
- The 1 GiB swap at the end of the SD card is used only for hibernation.

### Exchanging files with a PC (the FAT partition on the SD card)

The first partition of the SD card (FAT32, 1 GiB, label POMERA) is for exchanging files with a PC; a PC sees it when you insert the card. On Debian, mount it with the commands below (it is not mounted at boot).

```
sudo mkdir -p /mnt/sd
sudo mount -o uid=$(id -u),gid=$(id -g) /mnt/sd
```

When done, unmount it with `sudo umount /mnt/sd`, and power off before removing the SD card. The 2026.12.12 image lacks the mount point `/mnt/sd`, so the first line creates it (not needed on later versions, but harmless).

### Console language

Right after logging in, the console cannot show Japanese, so messages are in English. Japanese is shown inside `pometerm` or `fbterm` and in XFCE started with `startx`. In both, Hankaku/Zenkaku or Ctrl+Space toggles Japanese input (Mozc).

### Password and root

- The root account is locked. Use `sudo` as the user made on the first boot (it asks for your password).
- **If you forget your password, you can neither log in nor use `sudo`.** Then write the image again. Documents in your home directory are on the Linux (ext4) partition, which Windows and macOS cannot open directly; copy them off with a Linux PC before rewriting the card.

### Main software included

- Video: FDTP (select an MP4 or MOV file in its list and press v; H.264 and H.265, pictures only, console only)
- Writing: FDTP, vim, emacs, nkf
- Network: NetSurf (browser), curl, wget, git, rsync, ssh, cifs-utils (Windows shares)
- Archives: zip, unzip, unar, lhasa, bzip2
- Terminal and CLI tools: pometerm (made for the Pomera, with tabs, Japanese input and wallpapers; see `man pometerm`), fbterm, tmux, screen, htop, fdclone
- XFCE: xfce4-terminal, Thunar, pavucontrol (volume), blueman (Bluetooth)
- Audio: fluidsynth, alsa-utils
- Emulator: px68k-pomera (X68000)
- Network MIDI: pomera-rtpmidi (RTP-MIDI receiver, off by default)

## The stock editor and ATOK (pomera-stock)

`pomera` on the text console opens the DM250's own editor with ATOK, without a reboot; `Alt+Esc` returns to Debian (the editor's own menu item 編集終了 only closes the document). `pomera FILE` opens a document, and `Alt+e` in FDTP does the same. No stock files are in this image: they are read from your own unit's internal memory at the first boot and stored in `/var/lib/pomera-stock` (about 175 MB). Do not give that SD card, or copies of it, to others. If the automatic setup did not work, run `sudo pomera-stock-setup`. See the [pomera-stock README](https://github.com/yasoteien/pomera-stock/blob/main/README.en.md).

## X68000 emulator (px68k-pomera)

The Sharp X68000 emulator [px68k-pomera](https://github.com/yasoteien/px68k-pomera) is included and is updated from the apt repository (pomera-kernel-apt).

- Run `x68` on the text console (not under X) to start Human68k. Quit with `POWEROFF` or by holding ESC for 2 seconds.
- No X68000 software is included. `x68-get list` shows what can be downloaded from the original distribution sites; files are saved under `~/x68k`.
- The included IPL-ROM, CGROM and Human68k 3.02 (not GPL) were released free of charge by Sharp and other rights holders; see `/usr/lib/px68k-pomera/system/許諾条件.txt` for the terms.
- See `/usr/share/doc/px68k-pomera/README.md` and `MANUAL.md`.

## Television (One-Seg)

With a "torne", the digital TV tuner made for the PlayStation 3 in Japan, the DM250 shows One-Seg broadcasts. It works only where Japanese digital terrestrial TV can be received.

- You need the torne itself (checked with the CECH-ZD1 J), a TV aerial cable, a USB hub with its own power supply (the USB-C port of the DM250 does not supply power) and, for sound, a USB audio interface. The PlayStation 3 is not needed. It was tested with the B-CAS card left in the torne. The card is not read for One-Seg reception, but running without the card has not been tested.
- Connect them, then press **Alt+t** in the FDTP file list or run `pomera-torne` on the console. The first start looks for the stations by itself (about three minutes).
- Up, Down or Enter shows the list of stations; choose with Up and Down, and Enter. Left and Right go to the previous and next station, Shift+Up and Shift+Down change the volume, the number keys choose a station as on a TV remote control (`0` is 10, `-` is 11, `^` is 12), Tab shows the programme guide, menu/help or `h` opens the menu (programme information, sound, volume, settings, quit), and Esc closes what is shown; press it twice to quit.
- The guide is collected only when you open it. It holds up to 8 days and takes about 30 seconds a station (about 5 minutes for ten); the station you are watching is collected while you watch. There is one tuner, so you cannot watch while it collects the programmes of other stations.
- A bilingual broadcast starts with the main language only; the menu has the other one.
- The FDTP manual has an example that starts the X68000 emulator with Alt+t. This image uses Alt+t for the television, so use another key in `~/.fdtprc` for that example.
- The picture is One-Seg (320x180). Full-Seg and recording are not supported, and it does not run under X (XFCE).
- Reception goes on by itself a few seconds after the DM250 wakes from sleep. It is meant to do so too when the torne is unplugged and plugged in again, but that has not been checked on the machine.
- For the TV reception contract in Japan, see the information from NHK.

## Network MIDI (RTP-MIDI)

[pomera-rtpmidi](https://github.com/yasoteien/pomera-rtpmidi) turns the Pomera into an RTP-MIDI receiver: songs played on an iPhone, iPad or Mac are played by the USB MIDI sound modules connected to the Pomera. It is updated from the apt repository. **It is off by default, and no port is open until you turn it on.**

```
pomera-rtpmidi on       # start receiving (only on the network you are on now)
pomera-rtpmidi off      # stop and close all ports
pomera-rtpmidi status   # show the state and the destinations
```

- No password is needed when you are logged in at the Pomera itself. The settings screen of `rmp-jukebox` (F5) has the same switch.
- Checked senders: Retro MIDI Player Mobile on iPhone and iPad (turn on RTP-MIDI under the experimental features in its settings), and [RTP-MIDI LAN Connect](https://github.com/yasoteien/rtp-midi-lan-connect) on the Mac.
- **RTP-MIDI has no encryption and no authentication.** While it is on, any device on the same network can connect. Use it only on your home network, and turn it off when you do not use it or take the Pomera out.
- Ports: two UDP ports for each MIDI output, from 5004 up, and UDP 5353 (mDNS).

## Extras

Only in this SD image (not in the apt repository; they are updated with new image releases). See `/usr/share/doc/pomera-extras/README.ja.md`.

- `rmp-jukebox`: Retro MIDI Player for the Pomera. Plays MIDI/RCP songs on an external USB MIDI module (no built-in synthesizer; RTP-MIDI destinations on the LAN can be used after turning it on in the settings, F5; off by default). Console or X (XFCE menu: Multimedia).
- `tenmaho2`, `tenmaho3`, `tenmaho4`, `tenmaho5`, `tenmaho6`: prototype games (a side-scrolling shooter, mahjong, a roguelike, a 2D fighting game and an RPG; press H in `tenmaho4`, `tenmaho5` and `tenmaho6` for help). `tenmaho5` and `tenmaho6` are designed for a gamepad (Logitech F310, sold as Logicool F310 in Japan, in D mode); a keyboard also works. Console only; they draw directly to the screen and stop with "表示に失敗" under X.
- A sample song for `rmp-jukebox` with H.265 video and vocals is included. The backing plays on a GS sound module (such as the SC-88Pro), and the vocals come out of USB audio. It is in the `songs` folder of the home directory, or run `rmp-jukebox -p --wrd /opt/rmp-jukebox/songs/RMP_PageMekureba/rmp_song.mid`
- Chapter 6 is also in the iPhone/iPad version on the App Store (version 6.0.0 or later).
- The DM250 has a single USB port, so **a USB mouse can cause crackles in the sound**. Unplug the USB mouse while playing, or use a Bluetooth mouse.
- Remove them with `sudo apt purge pomera-extras`.

## ssh

**ssh is off by default.** To use it, run on the Pomera (sudo asks for your password):

```
pomera-ssh on       # turn ssh on and show the address
pomera-ssh off      # turn it off
pomera-ssh status   # show the state
```

Logging in as root over ssh is not allowed (`PermitRootLogin no`).

## Updates

**There are no automatic updates.** At login, the number of pending Debian security updates is shown (counted from the list of your last `apt update`; nothing is fetched automatically). To update, connect the cable and run:

```
sudo apt update && sudo apt full-upgrade
```

- **apt updates the Debian packages, the kernel, FDTP, `pomera-stock`, `px68k-pomera`, `pomera-rtpmidi` and `pometerm`. The extras (`rmp-jukebox` and `tenmaho2` to `tenmaho6`) are not updated:** they come with a new image.
- FDTP is updated by this as well, from its own apt repository (https://yasoteien.github.io/fdtp-apt/).
- The kernel and U-Boot are updated by this from the signed apt repository of yasoteien/pomera-kernel (https://yasoteien.github.io/pomera-kernel-apt/). A new kernel is tried once on the next boot and kept if it boots normally (see https://github.com/yasoteien/pomera-kernel).
- If the battery runs out during an update, the next boot finishes the pending package setup. If that fails, a notice at login shows how to fix it.

## Known issues

- **Wi-Fi is set up with nmtui.** Move between items with **Tab and the arrow keys**, and press Enter to choose (the screen does not show these keys). Run `nmtui` again to change the setting later.
- **The DM250 Wi-Fi supports 2.4 GHz only.** 5 GHz access points do not appear.
- Bluetooth is powered on from the start.
- **The browser is NetSurf (a light browser).** Firefox is not included. If you install it (`sudo apt install firefox-esr`), one or two pages open, but it is slow (about 50 seconds per page; three pages take about 610 MB) and the 1 GB of memory runs short easily.
- The SD card and the hibernation image (swap) are not encrypted. If you lose the card, assume its documents can be read.
- The user is in the `input` group (FDTP reads the keyboard directly), so other programs running as the same user can also read key input.
- The LocalSend browser receiving in FDTP is not encrypted (use it only on your own Wi-Fi).
- The image contains one binary whose source is not published (`fdtp-dict` of FDTP, which reads the built-in dictionary); see NOTICE.md.
- Keep a backup of important documents outside the SD card.

## If you are starting out, or using another image

- **If you are starting out, start from this image.** This image is the only setup that is tested.
- If you use ichinomoto's image with pomera-kernel or FDTP installed via apt, apt updates keep arriving as before, but that combination is not tested. Moving to this image is recommended (back up your files in your home directory first).
- **Users of the 2026.11.23 and 2026.11.28 images: rewriting the card with this image is recommended.** Without rewriting, the kernel moves to 7.3 with `sudo apt update && sudo apt upgrade`, and the fixes in this release (Japanese input in X, Hankaku/Zenkaku, upower, and others) install with `sudo apt update && sudo apt install pomera-image-fixes`. The extras are only in the image.
- No migration steps are given here. As a reference, see this (Japanese) article about moving a Debian 11 setup to Debian 13 while keeping as much as possible:

- https://note.com/yasoteien/n/n2ea462876585

## Sources and licenses

See [NOTICE.md](NOTICE.md). The change log is [CHANGELOG.md](CHANGELOG.md).
