> This page is only for developers. **DO NOT ACTIVATE THE DEVELOPER MODE**, unless you are knowing what you are doing!

## Enable Sandbox Mode

1. Close OBS Studio.
2. Open the folder `%APPDATA%\obs-studio\plugin_config\own3d` (WIN+R).
3. Open the `config.json`-file and add the `"sandbox": true,` attribute.
4. Profilt! (Start OBS Studio)

Example:

```json
{
  "sandbox": true,
  "UniqueId": "eyJ0eXAiOiJKV1Q........"
}
```

> **Remember:** **DO NOT EVER REPLACE, CHANGE OR SHARE YOUR UNIQUE ID!** It contains all your license and account information!

## Web Components

Web components are pre defined browser sources, that can be added as sources in obs studio. These web components can be debugged with the chrome developer tools within OBS Studio.

### Enable Browser Source Developer Mode

In order to access the developer tools of our web components, you need to enable the remote debugging port (eg. 12345). This can be done by modify the start file of OBS Studio:

```bash
"C:\Program Files (x86)\obs-studio\bin\64bit\obs64.exe" --remote-debugging-port=12345
```

After that, you can open OBS Studio Debug Tools in web:

[http://localhost:12345/](http://localhost:12345/)

> **Pro Tip:** You can also control Twitch and YouTube Players within OBS Studio Browser Sources. ;)

## Code Signing

> **Pro Tip:** This requires our certificate. The `.exe`-files are signed by GhostZero.

### Requirements

- [Windows 10 SDK (10.0.20348.0), version 2104](https://drive.google.com/drive/folders/1yDLHcNfQmKbX921DARquJgVlDgrpxoUC?usp=sharing) (You only need to select **Windows SDK Signing Tools for Desktop Apps**)
- [GlobalSign SAC Win x64 v10.8-R2](https://drive.google.com/drive/folders/1yDLHcNfQmKbX921DARquJgVlDgrpxoUC?usp=sharing)

### Optional
- Visual Studio 2019 (optional)
- Install own3d media GmbH Signing Certificate (optional; You can find them in the SafeNet Authentication Client)

### Bash Script

```bash
"C:\Program Files (x86)\Windows Kits\10\bin\10.0.20348.0\x64\signtool" sign /v /n "own3d media GmbH" /tr http://timestamp.digicert.com /td sha256 /fd SHA256 own3d*.exe
pause 10
```

## OBS: “Your Machine Token has been revoked.”

1. Restart OBS Studio.
2. Open the OWN3D Pro Theme Store.
3. A page blank should appear, click on "revoke token".
4. A new machine token will be generated.