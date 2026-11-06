Create an answer file that can automate Windows setup and bypass Windows 11 requirements. Choose from two presets, create your own with your config file, or your current selections.

## Configuration

Recommended Preset - The Recommended presets from the Windows Apps and Configuration tabs

Aggressive Preset - The Aggressive presets from the Windows Apps and Configuration tabs

Config File - Upload your Custom Preset .json file to integrate into an answer file. This includes User Apps (note: requires an internet connection upon reaching the desktop).

Current Selections - The current selections in the tool will be integrated into the answer file. This includes User Apps (note: requires an internet connection upon reaching the desktop).

## How to use

1) Select your configuration and click "Create Answer File". Keep the name "autounattend.xml" or it will be ignored during the OOBE.

2) Copy the "autounattend.xml" file to the root folder of your Windows USB, or integrate it into an ISO.

3) Boot from the drive and complete the setup. It will skip Windows 11 requirements.

4) Once at the desktop, let the PowerShell script run. Once completed, the PC will restart.

If you're installing while connected to the internet, the OOBE will try and install Windows updates. There is an option to skip them if wanted.

Winget/Chocolatey (User Apps) selections will need an internet connection to run/install.

An easy way on Windows to integrate the Answer file into the ISO is to use "AnyBurn" software. https://www.anyburn.com/download.php 

The Answer file template was created using Schneegans Unattended. The users selection is then placed into where the "Placeholder" line is. https://schneegans.de/windows/unattend-generator/