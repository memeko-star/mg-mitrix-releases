# MG-Mitrix Releases

This repository hosts **APK release files** for the **MG-Mitrix** Android app. Use the [Releases](https://github.com/memeko-star/mg-mitrix-releases/releases) page to download the latest version, or update from within the app via **Settings → App update**.

---

## About MG-Mitrix

**MG-Mitrix** is an Android app (Capacitor) for managing **income** (vendos, PPOE) and **expenses**, with an in-app dashboard and over-the-air updates.

### Features

- **Main menu** – Overview, Income, Expenses, MG/Mitrix Dashboard, Settings
- **Income (Vendos)** – Vendos by month; Add/Remove vendo (password); PPOE add/edit/remove (password); per-vendo income view
- **Expenses** – By month and category; add/edit/remove expense items (password for edit/remove)
- **Dashboard** – Configurable URL; in-app browser; “Open in browser”
- **Settings** – Dashboard URL, App version, App update (check for update, all versions, download APK), Change password, Export/Import backup
- **Security** – App password for vendo, expenses, and PPOE actions
- **Updates** – Check for update from Firebase; supports GitHub Releases or Drive APK links

### How to get the app

1. **From GitHub** – Go to [Releases](https://github.com/memeko-star/mg-mitrix-releases/releases), pick a version, and download the `.apk` under **Assets**.
2. **From the app** – If you already have MG-Mitrix installed, open **Settings → App update → Check for update** to see all versions and download.

---

## Repository purpose

- **Releases only** – This repo is used to store release assets (APKs) for MG-Mitrix. Version info and “update available” logic are managed via **Firebase Realtime Database**; this repo only serves the APK files.
- **Tags** – Each release is tagged (e.g. `v1.1`, `v1.2`, `v1.3`). Download URLs follow:  
  `https://github.com/memeko-star/mg-mitrix-releases/releases/download/<tag>/<filename>.apk`

---

## Links

- **Releases:** [github.com/memeko-star/mg-mitrix-releases/releases](https://github.com/memeko-star/mg-mitrix-releases/releases)
