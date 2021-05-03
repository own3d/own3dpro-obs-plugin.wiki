> The Plugin is currently only supported for Windows 10 (64 bit), Linux (Debian-like, Ubuntu-like) or MacOS 10.15 and newer.

## Installation on Windows 10 (64 bit)

We offer a signed installer, published by own3d media GmbH, for 64-bit Windows. You can download and install the latest version via [own3d.pro](https://own3d.pro/) (or here via [direct-link](https://own3d.pro/download-plugin)).

Just follow the instructions of the installer. If the installer asks you if you want to use an already existing installation path, just click OK.
The option "OWN3D Pro" appear within the Tools Menu (Tools » OWN3D Pro) after successful installation.

## Installation on Linux (Debian-like, Ubuntu-like)

1. Show Packet-Content of OBB.app
2. Copy File `own3d.so` to Contents/Plugins
3. Copy Folder `own3d` to Contents/Resources/data/obs-plugins

> Tested on OBS 27.0.0. Build from source via [Debian-based Build Instructions](https://obsproject.com/wiki/install-instructions).

## Installation on MacOS 10.15 and newer

1. Show Packet-Content of OBB.app
2. Copy File `own3d.so` to Contents/Plugins
3. Copy Folder `own3d` to Contents/Resources/data/obs-plugins

> Not tested.

## License Key

You will need a license key to activate the OBS plugin in OBS Studio. You will find them in your [Dashboard](https://own3d.pro/dashboard#/my-subscription). Please do not share this license key with anyone. Free membership allows you to pick and choose among all free designs. Additional overlays and functions will be activated as soon as you sign up for a paid membership.

# Known Bugs

## I can't find OWN3D Pro in Tools menu

You may want to check if our installation program has installed the plugin into the correct directory. This can be done by checking the installation folder of obs-studio. Typically the folder `C:\Program Files\obs-studio\obs-plugins\64bit` should contain the file `own3d.dll`. If this is not the case, look in the `C:\Program Files (x86)\obs-studio\obs-plugins\64bit` folder.

If you `own3d.dll` is located within the `C:\Program Files (x86)\obs-studio\obs-plugins\64bit` folder, our installer failed to move the files into the right folders. In this case, you need to move the files, including your language files from `C:\Program Files (x86)\obs-studio\` to `C:\Program Files\obs-studio\`.

> **Important:** Please make a backup in advance! We are not liable for damages or data loss.

## The download of a Theme stuck by 66%

This sometimes may happen, if you System username contains some illegal characters like `©éß`. Our installer cannot handle those characters yet.