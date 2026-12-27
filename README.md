# Nvertd's Scoop Bucket

This is a personal app bucket for [Scoop](https://scoop.sh), the Windows command-line installer.

A bucket is a collection of manifests, which are small files that tell Scoop where to download an app, how to check the download, and how to install, update and remove it. This one holds Windows apps I want to manage through Scoop.

## Where it is now

The bucket started on 18 December 2026 with PixelPerch and has grown to cover media, file tools, system tools and hardware drivers.

- **Portable apps** live entirely inside Scoop's folder, and their settings are kept when they update.
- **Apps with an official installer** are installed the way their makers intended. Most ask for admin approval, and some update themselves.
- **New versions** are picked up by an automated job that runs every four hours and updates the manifests.
- **Automated checks** test the manifest files on each change. They don't install the apps.

The manifests are in the [`bucket`](bucket) folder.

## Where it is going

The goal is to manage as many of my Windows apps as possible through Scoop, with updates handled automatically. Apps are added as I need them, so there is no fixed list or schedule.

## Add this bucket

Scoop needs Git to add buckets. If you don't have it, run `scoop install git` first.

```pwsh
scoop bucket add nvertd https://github.com/Nvertd/Nvertd-Scoop
```

## Apps

| App | Description | Install command |
| --- | --- | --- |
| [Aeri](https://aerimusic.app/) | Fast, native YouTube Music desktop app, formerly ytm-rs (portable). | `scoop install nvertd/aeri` |
| [Argus](https://argustask.com) | Fast, modern task manager. Uses the official installer, which asks for admin approval. | `scoop install nvertd/argus` |
| [Discord](https://discord.com) | The regular Discord app, from the official installer. It updates itself. | `scoop install nvertd/discord` |
| [Filee](https://filee.sh) | Drag-and-drop file converter (portable). | `scoop install nvertd/filee` |
| [Framework 13 drivers](https://resources.frame.work/downloads/laptop-13-pro/amd-ryzen-ai-300-series) | Windows driver bundle for the Framework Laptop 13 and 13 Pro (AMD Ryzen AI 300 Series), without the BIOS. Asks for admin approval and needs a restart. | `scoop install nvertd/framework13-amd-ai300-drivers` |
| [PixelPerch](https://github.com/Rover1218/PixelPerch) | Dynamic island and glass dock (taskbar replacement) for Windows 11. | `scoop install nvertd/pixelperch` |
| [Prism Download Manager](https://prismdl.site/) | Download manager and accelerator for files, videos and torrents (portable). | `scoop install nvertd/prismdl` |
| [TourBox Console](https://www.tourboxtech.com/en/downloads/windows/) | Configuration software for TourBox controllers. Uses the official installer, which asks for admin approval. | `scoop install nvertd/tourbox-console` |
| [USB Safely Remove](https://safelyremove.com/) | Safely removes USB and SATA devices and shows what is blocking them. Paid, with a 30-day trial. Uses the official installer, which asks for admin approval. | `scoop install nvertd/usb-safely-remove` |
