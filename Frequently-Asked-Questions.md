## **What versions of Windows are supported?**

This tool was designed for Windows 11 25H2 Home/Pro and has been tested on the recent 26H2 release. 

Most features should work on other Windows versions/editions, such as LTSC, but compatibility is not guaranteed. Some registry keys, settings or system components may differ between releases, potentially causing some tweaks to have no effect or conflicts.

Windows 11 LTSC IoT 2024 has been tested for Winget/Store install, but not other tweaks.

## **Can my changes be reverted?**

Yes. Most changes can be reverted. The only ones that cannot be are;

- **Solitaire (Windows Apps)** - Cannot be reinstalled via Winget.

- **Xbox Live (Windows Apps)** - Cannot be directly reinstalled. When installing the Xbox App, it will be reinstalled with it.

- **Set Wallpaper to "Solid Black" (Configuration)** - This will remove your current wallpaper and cannot be recovered.

## **What do the Windows Update options do?**

**Feature Updates** - Delay major Windows updates for up to 1 year, allowing time for bugs and compatibility issues to be fixed. With how buggy updates have been these past few major releases, it's worthwhile delaying.

**Security Updates** - Delay Windows Security updates for up to 2 weeks, allowing time for bugs and compatibility issues to be fixed. Delaying security updates will leave you vulnerable so it's recommended to delay a short amount of time. 1-4 days is ideal. 

## **What do the Defender/Security options do?**

**Automatic Sample Submission** - Sends suspicious files to Microsoft for analysis to help identify potential malware. 

**Virtualization-Based Security (VBS) / Core Isolation** - Isolates key security features and blocks unsafe drivers from loading. Disabling these can improve system performance slightly and fix stuttering issues in games, but reduces security. These won't affect most people but if you are downloading shady files or programs, it's recommended to keep enabled.
