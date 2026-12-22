# Install Permux

**DISCORD: https://discord.gg/pafDjQYcC8**

**I'M NOT RESPONSIBLE FOR ANY BRICK ETC**

For the **ASUS Chromebook CM14 (CM1406, MediaTek MT8189)** only.

## What you need

- A USB drive of **16 GB or more** (it will be erased) and the `permux-installer.img` image
- A charger (plugged in) and a battery above 50%
- A second USB drive for the firmware backup (only for GBB flags)
- A backup of your files: **everything on the Chromebook will be erased**
- Your own Chromebook. School or work managed devices are not supported UNLESS unenrolled with the Emudhroll exploit.

> **Never press Space or Enter on the developer screen.** It leaves Developer Mode and Permux will not boot.

## 1. Flash the image

Download the image from https://github.com/permuxlinux/releases If it is a `.img.xz`, you can flash it directly with [balenaEtcher](https://etcher.balena.io). You can also use Rufus in **DD Image** mode.

## 2. Enable Developer Mode

1. Power off. Hold **Esc + Refresh** and press **Power**.
2. Press **Ctrl + D** and confirm. ChromeOS data is wiped.

## 3. Open a ChromeOS shell

On the ChromeOS login screen, press **Ctrl + Alt + F2** (→ or Refresh key) and log in as `chronos` (no password).

## 4. GBB flags 0x19 (optional)

Permux works without them. They shorten the boot screen (about 30 s to 2 s) and force Developer Mode and USB boot. **A mistake here can brick the device.** Do it now, because it needs ChromeOS..

To skip it, go to step 5.

### 4.1 Check the security chip

Skip this step.

### 4.2 Open CCD

```bash
sudo gsctool -a -o
```

- `Press PP button now!`: press the power button **briefly**.
- `Another press will be required!`: **do not press**, wait.

It takes up to 5 minutes. The Chromebook reboots and **leaves Developer Mode (this is normal)**. Redo steps 2 and 3.

### 4.3 Allow unverified RO, then disable write protection

```bash
sudo gsctool -a -I AllowUnverifiedRo:always
sudo gsctool -a -I
```

`AllowUnverifiedRo` **must show `Always`. If not, stop here.** Then:

```bash
sudo gsctool -a -w disable
```

Do not power off until step 4.5 is finished.

### 4.4 Back up the firmware

```bash
cd /tmp
sudo flashrom -r bios.bin
sudo futility gbb --get --flags bios.bin
ls -l bios.bin
```

Copy `bios.bin` to your second USB drive. **If the read fails, stop.** `/tmp` is erased on reboot.

### 4.5 Write the flags

```bash
sudo futility gbb --set --flash --flags=0x19
sudo futility gbb --get --flash --flags
```

The result must be `0x00000019`. A write protection error means nothing changed: stop and note it. For any other error, **do not power off** and ask for help.

```bash
sudo gsctool -a -w enable
sudo reboot
```

Keep `AllowUnverifiedRo` on `Always`.

## 5. Allow USB boot

If the Chromebook rebooted, open the shell again (step 3).

```bash
sudo crossystem dev_boot_usb=1
```

You do **not** need to allow unsigned kernels: Permux kernels are signed with the public developer keys.

## 6. Boot the USB drive

Plug in the drive, reboot, and press **Ctrl + U** on the developer screen.

## 7. Install

The installer **opens by itself**. No commands are needed.

1. Choose the disk. **It will be erased.** Pick the internal storage to replace ChromeOS.
2. Create your account.
3. Choose **KDE Plasma** (full) or **XFCE** (light).
4. When it finishes, power off, remove the USB drive and power on.

Press **Ctrl + D** to boot from internal storage (or wait 30 s).

## After installing

```bash
permux info      # summary
permux update    # update everything
```

Suspend only works when Permux is on internal storage.

## Troubleshooting

| Problem | Fix |
|---|---|
| Black screen after an update | Hold the power button, then start again |
| Black screen right after changing GBB flags | Hold Power, tap Refresh twice, release Power, then redo steps 2, 3, 4.2 and 4.3. Verification is off for 15 minutes |
| "ChromeOS is missing or damaged" | Use the recovery drive |
| Still dead | Needs a SuzyQ cable or an external programmer, plus your `bios.bin` |

## Go back to ChromeOS

Press **Esc + Refresh + Power**, then follow the steps with the recovery drive. Everything is erased.
