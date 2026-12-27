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

## Apps and installation

**The [wiki](https://github.com/Nvertd/Nvertd-Scoop/wiki) introduces each app and shows how to install it.**
