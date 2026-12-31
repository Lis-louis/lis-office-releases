# lis Office

[日本語](README.md) | **English**

An office suite for documents, spreadsheets and slides in one app. It opens and saves `.docx`, `.xlsx` and `.pptx` files directly and does not convert them to a format of its own.

It is free to use. Make a copy of important files before you open them.

**The app starts in Japanese.** From version 0.1.9 you can switch it to English: open 設定 (Settings) and choose English under 表示の言葉 / Language. Versions up to 0.1.8 are in Japanese only.

> [!WARNING]
> **In versions up to 0.1.7, do not save files that contain pie charts.** All the colors in the pie chart turn black. This is fixed in 0.1.8, so please install the new version. Files that already turned black need their colors set again.

## Download

**Stable version 0.1.10** (recommended for most people)

| Your computer | Download | Size |
|---|---|---|
| Mac (M1 or later, macOS 15 or later) | [**lis-Office-0.1.10-mac-arm64.pkg**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.10/lis-Office-0.1.10-mac-arm64.pkg) | About 210 MB |
| Windows 11 (64-bit) | [**lis-Office-0.1.10-windows-x64-setup.exe**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.10/lis-Office-0.1.10-windows-x64-setup.exe) | About 154 MB |

[What's new](https://github.com/Lis-louis/lis-office-releases/releases/latest) · [Earlier versions](https://github.com/Lis-louis/lis-office-releases/releases)

<details>
<summary><b>Beta version</b> (for people who want to try new features early)</summary>

Beta versions may still have problems. Use the stable version for important files. If no problems are found, the same files become the stable version.

The current beta version is 0.1.11.

| Your computer | Download | Size |
|---|---|---|
| Mac (M1 or later, macOS 15 or later) | [**lis-Office-0.1.11-mac-arm64.pkg**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.11/lis-Office-0.1.11-mac-arm64.pkg) | About 210 MB |
| Windows 11 (64-bit) | [**lis-Office-0.1.11-windows-x64-setup.exe**](https://github.com/Lis-louis/lis-office-releases/releases/download/v0.1.11/lis-Office-0.1.11-windows-x64-setup.exe) | About 154 MB |

</details>

## Install on Mac

You need a Mac with Apple silicon (M1 or later), macOS 15 or later, and about 600 MB of free space.

1. Download the `.pkg` for Mac from the table above.
2. Double-click it. If macOS says it cannot be opened, close the message.
3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
4. Follow the installer. lis Office is placed in your Applications folder.

Steps 2 and 3 are needed because the app does not have Apple's paid signature and notarization. To check that your download is correct, compare the result of `shasum -a 256 <file name>` with `SHA256SUMS.txt`.

Updates: from version 0.1.9, new versions (about 200 MB) download in the background, and a message appears at the top of the app when one is ready. Click **Update** (更新する); your Mac asks for permission, then the app is replaced and opened again. To check yourself, open **Settings** (設定) and click **Check for updates** (更新を確認). In versions up to 0.1.8, use the menu bar at the very top of the screen: **lis Office → 更新を確認…**. You can turn off automatic updates in Settings.

To remove the app, move lis Office from Applications to the Trash.

## Install on Windows

You need Windows 11 (64-bit) and about 1.2 GB of free space. Updates temporarily need room for the previous version as well.

1. Download the `setup.exe` for Windows from the table above.
2. Double-click it. If you see "Windows protected your PC", click **More info**, then **Run anyway**.
3. Follow the installer. It installs only for your account, so no administrator password is needed. Open **lis Office** from the Start menu.

Step 2 is needed because the app does not have a paid signature. To check that your download is correct, compare the result of `Get-FileHash <file name>` in PowerShell with `SHA256SUMS.txt`.

Updates: from version 0.1.9, new versions download in the background and are installed when you close lis Office. Click **Update** to install one right away. You can turn off automatic updates in Settings. To remove it, go to **Settings → Apps → Installed apps**.

The Windows version was tested on a virtual Windows 11 PC running on an Arm Mac. **Printing, Japanese input and copying to and from other apps have not been tested yet.**

## What you can do

- Documents: headings, tables, images, headers and footers, page numbers, table of contents
- Spreadsheets: formulas and functions, charts, tables, pivot tables
- Slides: themes, animations, slide shows
- Working together: place spreadsheet tables and charts in slides or documents and update them when the original changes. Turn slides into a document, or tables in a document into a spreadsheet
- Save in another format, without changing the original file
  - Documents: PDF, Word 97-2003 (.doc), OpenDocument (.odt), rich text, plain text, web page, e-book (.epub)
  - Spreadsheets: PDF, Excel 97-2003 (.xls), OpenDocument (.ods), CSV (current sheet only), web page
  - Slides: PDF, PowerPoint 97-2003 (.ppt), OpenDocument (.odp), images (one PNG per slide)
- Printing, automatic saving, and going back to an earlier version

## Good to know

- Files may look different in Microsoft Office. Before you submit a file, export it to PDF and check it
- Do not open files from sources you do not trust. Some engine components still have known problems that could make the app freeze on specially crafted files. They will be updated when fixes are available
- Macros in files are never run
- On a Mac without fonts such as MS Mincho, a similar font is shown, so line breaks may change

## Problems and requests

Please use [Issues](https://github.com/Lis-louis/lis-office-releases/issues/new/choose). English is welcome. **Issues are public, so do not attach personal information or important documents.** For security problems, such as a program running just because a document was opened, follow [SECURITY](SECURITY.md).

## License and source

lis Office is free to use, but it is not open source. **You may not redistribute, modify, sell or reverse engineer it without permission.** You are free to use the documents you make with it. See [LICENSE.txt](LICENSE.txt) (in Japanese) for details. Components made by others are covered by their own licenses, which take priority for those components.

- The editing engine is Collabora Office, which is based on LibreOffice technology and mainly under MPL-2.0. The changes made to it are in `engine-patches` in the `bridge` source below. Original source: <https://github.com/CollaboraOnline/online.mirror/tree/37956547b5b56ba3f63f22b096347b7b723bf47d>
- The source of the part that connects to the engine (`bridge`, MPL-2.0) is `lis-bridge-<version>-source.zip` on each release page
- The full list of components and licenses is in the app, under **設定** (Settings) → **使っている部品とライセンス** (Components and licenses)

lis Office is developed by an individual and is not affiliated with Microsoft, Collabora or The Document Foundation. Word, Excel and PowerPoint are trademarks of Microsoft.

If this page and the Japanese page differ, the Japanese page takes precedence.
