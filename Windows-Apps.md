Uninstall/Reinstall Windows apps. Remove locally or from the PC entirely with Deep Clean. Unpin all Start Menu and Task Bar apps. Two presets are available.

## **Uninstall List**

- 🟢 **Calculator** - Built-in Calculator app.
- 🟢 **Camera** - Built-in Camera app for photo/video capture.
- 🟢 **Clock** - Built-in Clock app for alarms, timers etc.
- 🟢 **Copilot** - Microsoft's AI Copilot app.
- 🟢 **Copilot - Microsoft 365** - The Microsoft 365 Copilot app (formerly the Microsoft 365 / Office app).
- 🟢 **Dev Home** - Microsoft's developer dashboard app for setting up dev environments.
- 🟢 **Family** - Microsoft's Parental Controls app.
- 🟢 **Feedback Hub** - App for sending feedback and bug reports to Microsoft.
- 🟠 **Game Bar** - Microsoft's gaming overlay that can display an FPS counter, do clip recording etc.
- 🟠 **Get Help** - Microsoft's help app. A more advanced version of the "Windows Troubleshooter" with search, prompts, tools etc.
- 🟠 **Media Player** - Microsoft's built-in music and video player.
- 🟢 **Microsoft Bing** - Microsoft's Bing search app.
- 🟢 **Microsoft Clipchamp** - Microsoft's built-in video editor.
- 🔴 **Microsoft Edge** - Microsoft's built-in web browser based on Chromium.
- 🟢 **Microsoft News** - Microsoft's News app.
- 🟠 **Microsoft Store** - Microsoft's Store app.
- 🟢 **Microsoft Teams** - Microsoft's communication app for chat, voice, calls, file sharing etc.
- 🟢 **Microsoft To Do** - Microsoft's task/to do list app.
- 🟢 **Mobile Devices** - Windows background component that links your PC with connected mobile devices.
- 🟠 **Notepad** - Microsoft's modern/updated version of Notepad.
- 🟢 **OneDrive** - Microsoft's cloud storage client.
- 🟢 **Outlook** - Microsoft's email app.
- 🟢 **Paint** - Microsoft's basic image editing app.
- 🟠 **Phone Link** - Connects your phone to Windows, giving access to messages, calls, notifications, photos and other phone features.
- 🟠 **Photos** - Windows' built-in photo viewer and basic editor.
- 🟢 **Power Automate** - Microsoft's desktop automation/workflow app.
- 🟢 **Quick Assist** - Built-in screen sharing/remote support tool.
- 🟠 **Snipping Tool** - Screenshot and screen-capture tool.
- 🟢 **Solitaire Collection** - Solitaire game.
- 🟢 **Sticky Notes** - Notes app.
- 🟠 **Terminal** - Modern Windows command-line app that combines Command Prompt and PowerShell.
- 🟢 **Voice Recorder** - Voice recording app.
- 🟢 **Weather** - Microsoft's Weather app.
- 🟠 **Xbox App** - Windows app for Xbox games, friends, achievements and Game Pass.
- 🟠 **Xbox Live** - Xbox App component used for sign-in and friends pop-ups.

🟢 Safe - Safe to remove. 

🟠 Advanced - Safe to remove but with some caution. Likely a dependency for something (ie Game Bar, Xbox App) or would need to be replaced by a user app (ie Music/Video player)

 🔴 Not Recommended - Not recommended to uninstall, but has the option to. 

## ⚠️ **Caution when removing these apps**

**Game Bar** - AMD Ryzen chipset drivers use Game Bar to detect if a game is running. This does core parking for multi-chiplet/CCD/CCX CPUs (ie 3900X, 9950X3D). Without detection, there may be stuttering or performance dips due to instructions passing between the chiplets/CCD/CCX. You can manually set this up yourself with core affinities, but this tool does not cover that.

**Xbox Live** - If you play any Microsoft games (ie Halo, Forza), the Xbox App and its dependencies will need to be installed. You can re-install it via this tool or [download it from Microsoft officially](https://www.xbox.com/en-us/apps/xbox-app-on-pc). Installing the Xbox App will also download the required dependencies.

**Terminal** - Command Prompt and PowerShell still work without it, in the older console window.

**Microsoft Edge** - A caution for inexperienced users as without a web browser they might experience a "soft-lock" without knowing how to download a browser. Safe to uninstall otherwise. WebView is not affected.

## Notes on specific apps

**Copilot** - Copilot comes in two forms: the older Store app and the newer app that is built on Microsoft Edge and installs like a regular program. Both are removed.

**Outlook / Dev Home** - Windows Update has scheduled jobs that quietly reinstall these. The jobs are blocked before the app is removed.

**Microsoft Teams** - Removes both the new and classic Teams, plus the "Teams Machine-Wide Installer" if present. May try to reinstall itself after a Windows Update.

**Microsoft Store** - Winget isn't uninstalled and can still be used.

## Unpin Apps

- Clears all pinned apps from the Start menu and taskbar, including user pinned apps.

- Clears the promoted "LinkedIn" and "WhatsApp" shortcuts from the Start menu. These are placeholders and cannot be uninstalled via traditional means.

- A restart may be required.

- On recent Windows 11 builds, Microsoft has locked Edge, Settings and File Explorer to the Start menu and have to be unpinned manually.

## Deep Clean

Deep Clean will remove apps from the PC entirely, rather than the current user. 

<u>**When using Deep Clean**</u>

- Apps will take longer to uninstall. 
- Reinstalling apps will take significantly longer as they will need to download/install the full package.
- Windows Update won't reinstall an app.

<u>**Without using Deep Clean**</u>

- Apps will uninstall quicker.
- Most apps can be reinstalled very quickly.
- Windows Update may randomly reinstall an app.

## Presets

<u>**Recommended**</u>

While it's safe to remove all apps, this is more curated towards the user using Microsoft's in-built apps and keeping dependencies (ie Game Bar, Xbox App).

<u>**Aggressive**</u>

For more advanced users that will replace Microsoft's apps with their own and are fine with removing/reinstalling dependencies such as Game Bar + Xbox App.

## Reinstall

The following two apps cannot be reinstalled via Winget.

- Solitaire
- Xbox Live

When reinstalling the Xbox App, Xbox Live will be reinstalled with it. 

If Deep Clean was used, reinstalling apps will take significantly longer as they will need to download/install the full package.

## Detect Installed Apps

Can detect installed apps. This is then displayed in the Status section.