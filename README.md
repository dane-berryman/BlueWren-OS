<p align="center">
  <a href="assets/branding/bluewren-os.webp"><img src="assets/branding/bluewren-header.svg" width="460" alt="BlueWren OS logo featuring the Australian Superb Fairywren"></a>
</p>

# BlueWren OS

BlueWren OS brings together a customisable Cinnamon desktop and a collection of Linux applications for Fedora. Inspired by the Australian superb fairywren, the planned desktop pairs a dark theme with aqua accents, a menu you can organise yourself and a single panel for everyday controls.

**Project status — early development.** You can try the four components below on an existing Linux installation. A unified Fedora installer and a bootable ISO are still on the roadmap.

## What's included

| Component | What you can do |
| --- | --- |
| [MenuWren](https://github.com/dane-berryman/MenuWren#readme) | Drag applications between categories, rename shortcuts and choose which category opens first. MenuWren customises a per-user copy of Cinnamon’s Menu applet. |
| [Quick Settings](https://github.com/dane-berryman/quicksettings-cinnamon#readme) | Manage Wi-Fi, Bluetooth, VPN, sound, brightness, power and KDE Connect from the Cinnamon panel. |
| [DriveWren](https://github.com/dane-berryman/DriveWren#readme) | Check drives kept in long-term storage and print maintenance records offline. The included development build is read-only. |
| [PhosphorDeck](https://github.com/dane-berryman/PhosphorDeck#readme) | Play local music and playlists with a GTK 3 and GStreamer player. |

## Get started

Use Fedora with Cinnamon for the desktop components. If you only want one application or applet, follow its link above for dependencies and setup instructions.

To download the whole collection, install Git and clone the repository with its submodules.

```bash
sudo dnf install git
git clone --recurse-submodules https://github.com/dane-berryman/BlueWren-OS.git
cd BlueWren-OS
git submodule status
```

Cloning downloads the source files and leaves your desktop unchanged. Each component has its own README in its directory under `apps/` or `applets/`.

### Choose a first component

Quick Settings is a good starting point on Fedora 45 with Cinnamon 6.8.4. Its maintainer tested that combination. MenuWren’s installer was tested against Cinnamon 6.8.7 and stops if it cannot apply its changes cleanly. Check your version before installing either applet.

```bash
cinnamon --version
```

### Update an existing checkout

Each submodule points to a specific commit. From the BlueWren OS directory, run these commands to get the revisions selected by the project. The second command also fills empty component directories if you originally cloned without `--recurse-submodules`.

```bash
git pull --ff-only
git submodule update --init --recursive
```

These commands update the source checkout. Follow each component’s instructions to update installed copies.

## Roadmap

- [ ] Package the Mint-Y-Dark-Aqua desktop layout and matching icons, including the 3D Printing folder and Nemo sidebar icon.
- [ ] Integrate [DielScape](https://github.com/dane-berryman/DielScape) for wallpapers that change throughout the day.
- [ ] Provide a Fedora Cinnamon setup script with a preview, backup and rollback option.
- [ ] Build and test a bootable BlueWren OS image.

## Contributing

For desktop integration problems, [open a BlueWren OS issue](https://github.com/dane-berryman/BlueWren-OS/issues) with your Fedora release, Cinnamon version, steps to reproduce and the output of `git submodule status`. For a bug confined to one component, use that component’s repository.

## Credits and licensing

BlueWren OS is an independent project built around Fedora and Cinnamon. Quick Settings builds on [Lucio Torelli’s original applet](https://github.com/luciotorelli/quicksettings-mint). Each component retains its own licensing terms. Check its repository before redistributing it.
