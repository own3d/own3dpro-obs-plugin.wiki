# Install OWN3D Pro

To install OWN3D Pro, you may want to [download](https://own3d.pro/download-plugin) our latest OWN3D Pro installer. After download, just run the installer file by clicking the `.exe` file.

# Known Bugs

## I can't find OWN3D Pro in Tools menu

You may want to check if our installation program has installed the plugin into the correct directory. This can be done by checking the installation folder of obs-studio. Typically the folder `C:\Program Files\obs-studio\obs-plugins\64bit` should contain the file `own3d.dll`. If this is not the case, look in the `C:\Program Files (x86)\obs-studio\obs-plugins\64bit` folder.

If you `own3d.dll` is located within the `C:\Program Files (x86)\obs-studio\obs-plugins\64bit` folder, our installer failed to move the files into the right folders. In this case, you need to move the files, including your language files from `C:\Program Files (x86)\obs-studio\` to `C:\Program Files\obs-studio\`.

> **Important:** Please make a backup in advance! We are not liable for damages or data loss.

## The download of a Theme stuck by 66%

This sometimes may happen, if you System username contains some illegal characters like `©éß`. Our installer cannot handle those characters yet.