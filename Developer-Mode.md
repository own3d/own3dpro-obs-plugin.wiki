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

## OBS: “Your Machine Token has been revoked.”

1. Restart OBS Studio.
2. Open the OWN3D Pro Theme Store.
3. A page blank should appear, click on "revoke token".
4. A new machine token will be generated.