To use your own icons, simply create the image files you want to replace, renaming them after [the existing ones](https://github.com/tnodir/fort/tree/master/src/assets/icons), and place them in the "icons" folder within the Fort Firewall installation directory.

After adding the custom icons, restart the application, and Fort Firewall will display your chosen icons in place of the default ones.

![image](https://user-images.githubusercontent.com/77551811/237059027-2b831cfe-b124-43cc-81a5-1d7ce397c113.png)

![image](https://user-images.githubusercontent.com/77551811/237059404-dc48fc94-7733-429e-b08c-716d146bc7d4.png)

![image](https://user-images.githubusercontent.com/77551811/237059665-091c7109-9bb7-49f5-b8a0-8787a53174f4.png)

## Country flags

The country flags are replaced the same way, by files named after [the existing ones](https://github.com/tnodir/fort/tree/master/src/assets/flags) (the country's two-letter code, e.g. "de.png") in the "flags" folder next to the "icons" folder. The "icons" folder must exist too, even if empty: the custom files are looked for only when it does.

The "zz.png" flag is the icon of the Connections window's **Country** column header.

## Tray icons only

A custom icon replaces the default one everywhere: e.g., "icons/fort.png" changes the tray icon and the windows' icons. To change only the tray icon, give your files other names than the existing ones and list them in the "icons.ini" file in the same "icons" folder:

```ini
[tray]
normal=tray.png
block_inet=tray_orange.png
block_lan=tray_orange.png
block_inet_lan=tray_red.png
block_all=tray_deny.png
disabled=tray_off.png
```

The keys of the `[tray]` section are the tray icon's states:

| Key | State | Default icon |
|---|---|---|
| `normal` | **No Block** | `fort.png` |
| `block_inet` | **Block Internet Traffic** | `fort_orange.png` |
| `block_lan` | **Block LAN Traffic** | `fort_orange.png` |
| `block_inet_lan` | **Block Internet and LAN Traffic** | `fort_red.png` |
| `block_all` | **Block All Traffic** | `fort_deny.png` |
| `disabled` | **Filter Enabled** is off, or the driver isn't loaded | `fort_gray.png` |

A path is relative to the "icons" folder, or absolute. A state not listed, or whose file doesn't exist, keeps its default icon. The icons of the disabled filtering and of the alerts are still drawn over the tray icon.

Restart the application after changing the file.
