# Thirty Two by 32

Plan your LEGO city before you build it.

This repository provides downloads for macOS, Windows, and Linux, along with SHA-256 checksums and a change log.


## macOS

The universal DMG supports Intel and Apple silicon Macs.

Open the DMG and drag ThirtyTwoBy32 into Applications. Launch the app from Applications.

To verify the download, save the checksum file in the same folder as the DMG. Open that folder in Terminal and run:

```sh
shasum -a 256 -c ThirtyTwoBy32-macOS-universal.dmg.sha256
```

## Windows

Use the Windows app store or download the installer directly.

Run the installer and follow the installation prompts.

To verify the download, save the checksum file in the same folder as the installer. Open that folder in PowerShell and run:

```powershell
Get-FileHash -Algorithm SHA256 .\ThirtyTwoBy32-windows-x64-setup.exe
```

Compare the result with the hash in the checksum file.

## Linux

Use the Linux app store or download the AMD64 Snap directly.

To verify the download, save the checksum file in the same folder as the Snap. Open the download folder in a terminal and run:

```sh
sha256sum -c thirtytwoby32_amd64.snap.sha256
```

To install the downloaded Snap, open the download folder in a terminal and run:

```sh
sudo snap install --dangerous ./thirtytwoby32_amd64.snap
```

## Updates

Use **Check for Updates** in the application menu on macOS or the Help menu on Windows and Linux. When an update is available, obtain it using your original download or installation method.

Review the Change Log for details about version changes.
