# EndeavourOS Triton – Released at dec. 30 2026

## Highlights

- **The live session now runs on Wayland.** The KDE Plasma live environment starts a Plasma Wayland session instead of X11. This gives proper autoscaling in VMs and on HiDPI displays, and keeps the ISO ready for the future.
- **Keymap switching in the live session:** under Wayland, the keyboard layout no longer switches automatically. Use the new layout switcher in the panel or the keymap button in Welcome.
- **COSMIC is now an installable desktop**, with `cosmic-greeter` and the EndeavourOS `eos-settings-cosmic`.
- **New Sway setup.[by joekamprad]** It replaces the i3 option and comes as a ready-to-use tiling Wayland setup (waybar, fuzzel, swaync, swayosd, gtklock, nwg-displays and more). Login goes through **greetd + tuigreet**, and the installer writes the greetd config, including autologin. It automatically add nvidia start option to sway startup, in case Nvidia is in use.
- **Reworked NVIDIA handling** for the live session and the installed system (see [NVIDIA / GPU](#nvidia--gpu)).

## Desktop selection changes

- Added: **COSMIC**, **Sway**
- Removed: **MATE**, **LXDE**, **i3** (i3 is replaced by Sway)
- **Budgie** is left out for now. On Arch it ships as a Wayland session, which isn't mature yet. It will come back once it works well.
- **Light and dark mode** now work fully on **Plasma**, **GNOME** and **COSMIC**, and the wallpaper switches along with the mode.
- **Plasma:** `plasma-x11-session` and `kgamma` are removed. Plasma is now Wayland only. `tesseract-data-eng` is added so Spectacle can do text recognition (OCR). Only the English data is installed, so no wrong default language data gets pulled in.
- The general "X11" netinstall group is gone. Each X11-based desktop (Xfce, Cinnamon, LXQt…) now pulls in the Xorg packages it needs itself.
- `vi` is replaced by `ex-vi-compat`, and `mesa-utils` moved into the base tools.

## Live session (ISO)

- The live session still starts the same minimal way, without a display manager. Before, `.bash_profile` launched X11 through `xinit`; now it starts the Plasma Wayland session directly from TTY1. Session output goes to `/tmp/live-session.log`, so the console stays clean and users don't see confusing, irrelevant warnings.
- **Keymap switching:** under Wayland, the live session no longer switches the keyboard layout automatically. To work around this:
  - A **keyboard layout switcher** is now in the panel (right side, flag with label), preloaded with us, es, de, ru, cn, jp, it and fr (bépo).
  - **Welcome** has a new button to switch the keymap.
- Theming fixes for GTK and icons in the live session (user and root apps).
- **Power settings:** making sure the live session can not auto-suspend, and closing the lid does nothing. Battery profiles use power-saver.
- **Firefox** opens endeavouros.com as its start page (through policies), and the first-run and "default browser" prompts are disabled.
- `spice-vdagentd` runs with `-x -X`, which improves the QEMU/SPICE guest integration under Wayland.
- New tool: **hardinfo2**.
- Optional **"Community Editions" launcher:** an entry in the application menu (no panel icon) lets you pick a Community Edition and add its script to the installer.
- The date on the live wallpaper is now smaller, and the MOTD links are updated (Calamares now on Codeberg, Mastodon instead of Twitter).
- Removed: the Xorg stack, `wl-clipboard`/`xclip`, and the Intel legacy GPU installer (`xf86-video-intel` support is dropped).

## NVIDIA / GPU

- **Default boot option ("open source drivers – all GPUs"):** a new early-boot service (`nouveau.service` → `hide-nvidia`) runs when the `nouveau-boot` option is set and an NVIDIA GPU is present. It blocks the proprietary modules, loads nouveau, and sets Mesa/NVK as the EGL/GLX/Vulkan driver. This fixes boot problems on NVIDIA systems with the default option. `nvidia-persistenced` is masked there as well. `vulkan-nouveau` is added.
- **NVIDIA boot option (RTX/Turing and newer)** now passes `nvidia=1`.
- **Calamares hardware detection follows the boot option:** without `nvidia=1`, the installed system gets the **free drivers** (nouveau/NVK). With `nvidia=1` it gets the NVIDIA drivers. This applies to both online and offline installs.

## Calamares

- **Merged upstream Calamares** (3.4.x, up to September 2026). Notable changes:
  - **plasmalogin** display manager support. The Plasma login manager is now used for KDE.
  - Partition alignment fixes, including correct **4K alignment** for manual partitioning and sector handling when replacing a partition.
  - BIOS/GPT: the legacy boot flag is no longer set on the root partition.
  - NVMe and MMC disks are now correctly detected as SSDs (mount options).
  - The bootloader install path is filled in correctly when you open manual partitioning, and a logic error on BIOS-only systems is fixed.
  - Qt6/Wayland: reverted the `createWindowContainer` change, which fixes keyboard input in QML modules (keyboardq/usersq) under pure Wayland.
  - Support for non-geographic time zones, plus updated translations.
- **KPMcore fix:** fixed an issue with the latest KPMcore version; dalto's upstream fix is cherry-picked into our fork.
- **usersq fix:** the users page now follows the language you choose on the welcome page.
- **greetd** is now a supported display manager. The displaymanager module is fixed to work with greetd and knows the COSMIC session.
- The lightdm module also searches the alternative greeter path (`/usr/share/lightdm/greeters`).
- **Keymap fix:** the X11 keyboard layout is synced to `/etc/vconsole.conf` (XKB variables), so systemd-localed and xkeyboard-config agree. This fixes wrong keymaps on the installed system.
- **GRUB:** `GRUB_DISABLE_BOOTNEXT=true` is set.
- **Broadcom Wi-Fi:** switched from `broadcom-wl` to **`broadcom-wl-dkms`** (plus `dkms`) in the live session, and for online and offline installs, because `broadcom-wl` was removed from the Arch repos.
- New installer logos and branding for Triton, new preview images for COSMIC and Sway, and updated slides.

## Build / under the hood

- mkarchiso is rebased on **archiso 91-1**.
- Mirror ranking (reflector by country) now runs early in `run_before_squashfs.sh`, before any packages are fetched.
- Clearer build logs, including a skel file validation with file count and size.
- Calamares is no longer pulled from the repo for the ISO build; a local build is expected (`prepare.sh` comments out the package automatically).
- CI: the GitHub → GitLab sync is reworked.

## Known issues / notes

### Live session

- The keyboard layout does not switch automatically under Wayland. Use the layout switcher in the panel (right side) or the keymap button in Welcome.
- Calamares runs still through XWayland in the live session.

### Wayland live session in VMs

- **QEMU/SPICE:** copying from guest to host does not work, and drag-and-drop is not available.
- **VMware (open-vm-tools):** clipboard sync is unreliable, and drag-and-drop is not available.
- **VirtualBox:** no clipboard sync and no drag-and-drop.

### Installed system

- Xfce, Cinnamon and LXQt still use X11 by default on the installed system. No desktop is forced onto Wayland.


### ISO Package Versions:

calamares 26.12.1.6-1
firefox 162.0.2-1
linux 7.3.11.arch1-2
mesa 1:26.3.3-1
nvidia-utils 620.85.02-1
nvidia-open 620.85.02-8
vulkan-nouveau 1:26.3.3-1
vulkan-radeon 1:26.3.3-1

