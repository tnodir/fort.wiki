Fort Firewall is a user-friendly yet advanced security tool for Windows 7 and above.
It offers easy-to-use protection for beginners and customizable options for experienced users.

***

### Own kernel

Fort Firewall employs its own kernel driver, which is based on the Windows Filtering Platform (WFP). WFP is a set of system services and APIs provided by Microsoft that allows developers to create network filtering applications for Windows.

By using its own kernel driver based on WFP, Fort Firewall can efficiently and securely filter network traffic, ensuring high performance and reliability. This approach provides a solid foundation for Fort Firewall's advanced features and enables seamless integration with the Windows operating system.

***

### Filtering logic

#### Filtering, when Driver is not running:

1) If "Block traffic when Fort Firewall is not running" is on, then _**BLOCK**_

#### Filtering, when Service is not running:

1) If **address** is 127.* or 255.255.255.255 and "Filter Local Addresses" is off, then _**PERMIT**_

2) If "Block traffic when Fort Firewall is not running" is on, then _**BLOCK**_

#### Filtering, when Service is running:

1) If "Filter Enabled" is off, then _**PERMIT**_

2) If "Block All Traffic" is on, then _**BLOCK**_
3) If **address** is 127.* and "Filter Local Addresses" is off, then _**PERMIT**_

4) If "Block Internet and LAN Traffic" is on, then _**BLOCK**_
5) If **address** is 255.255.255.255 and "Filter Local Addresses" is off, then _**PERMIT**_

6) If **address** is from "Local Network Addresses" and "Filter Local Network" is off, then _**PERMIT**_
7) If "Block Internet Traffic" is on, then _**BLOCK**_

8) If **address** is from "Block Internet Addresses", then _**BLOCK**_

9) If Global Rule, applied **before** Apps, is filtered, then _**PERMIT**_/_**BLOCK**_

10) If **app path** is blocked, then _**BLOCK**_
11) If **app's** Group is disabled, then _**BLOCK**_
12) If **app** has "Block Internet Traffic" and **address** is not from "Local Network Addresses", then _**BLOCK**_
13) If **app** has Zones and **address** is rejected or not accepted by Zones, then _**BLOCK**_

14) If **app's** Rule is [filtered](https://github.com/tnodir/fort/wiki/Rules#rules-filtering-logic), then _**PERMIT**_/_**BLOCK**_

15) If Global Rule, applied **after** Apps, is filtered, then _**PERMIT**_/_**BLOCK**_

16) _**PERMIT**_/_**BLOCK**_ due to “Filter Mode” option

***

### Connections logging logic

1) If the Options: Statistics: "Collect ... connections" is off, then _**DO NOT LOG**_
2) If the Program: More: "Collect ... connections" is off, then _**DO NOT LOG**_
3) If the Rule: "Collect ... connections" is off and the filter does not have "LOG" option, then _**DO NOT LOG**_
4) If the Rule: "Collect ... connections" is on and the filter has "NOLOG" option, then _**DO NOT LOG**_
5) Else _**LOG**_ the connection

***

### Command-line parameters

`FortFirewall.exe -c ` ...
```
home show
filter on|off|report
filter-mode learn|ask|block|allow|ignore|report
block no|inet|lan|inet-lan|all|report
prog allow|block|kill|add|del|report [app-path]
group on|off|report [group-index]
rule on|off|report <rule-name>
rule set-text|get-text <rule-name> <file-path>
graph show|hide|switch
conf update-driver
backup export|import [dir-path]
zone update
```

For example, the `FortFirewall.exe -c home show` command will open the "My Fort" window of running Fort instance.

The `report` commands return also as exit code, starting from `70`.

***

### Keyboard Shortcuts

See the Options window: Interface:
- Hot Keys: configure Menu's actions
- Tray: configure Icon's actions

Special Shortcuts in the Statistics window:
- use "Ctrl + Double mouse click" on some tab to initially open it on window's opening (applicable for top tabs and for traffic's period tabs)

***

### SvcHost.exe service names

By using SvcHost.exe service names, Fort Firewall effectively filters network traffic.

![Picture3](https://user-images.githubusercontent.com/77551811/237048802-cadbdf32-7d39-4c76-b0d7-6cfdb1dbc7d2.png)

***

### Custom icons

With the ability to add your own custom icons, Fort Firewall allows you to personalize the look and feel of your firewall.
See the [details](https://github.com/tnodir/fort/wiki/Custom-icons).

![image](https://user-images.githubusercontent.com/77551811/237059665-091c7109-9bb7-49f5-b8a0-8787a53174f4.png)

***

### Portability

Fort Firewall offers a portable installation option. This enhances flexibility, as you can carry it on a USB stick or other portable devices. Furthermore, it leaves no trace on the host system, enhancing privacy.

#### Disadvantages of the portable installation:
- you have to run the program as Administrator.

Please don't remove the `README.portable` file, as this will reverse the portability of the application!

#### How to uninstall a portable installation:

- Run the Fort Firewall as Administrator.
- Open the 'My Fort' window and click on Portable: `Uninstall` button.
- Close the running Fort Firewall.
- Delete the Fort Firewall application's folder.

***

### Password Protection
Password protection of settings enhances security by requiring a password to access and modify critical firewall configurations, effectively preventing unauthorized changes. This safeguard ensures that only authorized users can manage the firewall settings, strengthening system security.

![image](https://github.com/tnodir/fort/assets/77551811/6ff2dc46-99ba-41cc-9853-5a7294f4c5af)

![image](https://github.com/tnodir/fort/assets/77551811/63f8ae75-ff37-4550-8f7d-92a5461c2457)

#### How to remove a forgotten password:

- Edit "FortFirewall.ini" to remove "passwordHash=" line.
- Remove "HKLM\SOFTWARE\Fort Firewall\passwordHash" key from Registry.

***

### Comparison with other firewalls

- FFw: [Fort Firewall](https://github.com/tnodir/fort)
- CF: [Comodo Firewall](https://www.comodo.com/antivirus-internet-security/#firewall)
- NL: [NetLimiter](https://www.netlimiter.com)
- WFC: [Binisoft Windows Firewall Control](https://binisoft.org/wfc)
- TW: [TinyWall](https://tinywall.pados.hu)
- Sw: [Simplewall](https://github.com/henrypp/simplewall)
- GW: [GlassWire](https://www.glasswire.com)
- Pm: [Portmaster](https://github.com/safing/portmaster)
- PB: [PeerBlock](https://www.peerblock.com)

 Feature                                                     | FFw | CF  | NL  | WFC | TW  | Sw  | GW  | Pm  | PB  |
-------------------------------------------------------------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
 Has own driver (based on WFP)                               |  +  |  +  |  +  |  -  |  -  |  -  |  +  |  +  |  +  |
 Network rules per program                                   |  +  |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  -  |
 Domain names in network rules                               |  -  |  +  |  +  |  -  |  -  |  -  |  -  |  +  |  -  |
 Pause connection on notification                            |  -  |  +  |  +  |  -  |  -  |  -  |  -  |  +  |  -  |
 Wildcards in program paths                                  |  +  |  +  |  +  |  ~  |  -  |  -  |  -  |  -  |  -  |
 Parent process based rules                                  |  +  |  +  |  -  |  -  |  ~  |  -  |  -  |  -  |  -  |
 Speed limiting                                              |  +  |  -  |  +  |  -  |  -  |  -  |  -  |  -  |  -  |
 Program groups                                              |  +  |  ?  |  +  |  +  |  -  |  -  |  -  |  -  |  -  |
 Traffic statistics                                          |  +  |  ?  |  +  |  -  |  -  |  -  |  +  |  +  |  -  |
 SvcHost services handling for Windows Update                |  +  |  ?  |  ?  |  -  |  -  |  -  |  -  |  -  |  -  |
 Effective IP list filtering with thousands addresses        |  +  |  ?  |  ?  |  -  |  -  |  -  |  -  |  -  |  +  |
 Boot time filter                                            |  +  |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  -  |
 Password protection of settings                             |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  +  |  -  |
 Separate Windows Service                                    |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  +  |  -  |
 Can filter localhost (127.0.0.1)                            |  +  |  +  |  +  |  -  |  +  |  +  |  -  |  +  |  +  |
 Customizable block-lists to (auto)download                  |  +  |  ?  |  +  |  -  |  -  |  -  |  -  |  -  |  +  |
 Open Source                                                 |  +  |  -  |  -  |  -  |  +  |  +  |  -  |  +  |  +  |
 RAM usage (~ MB)                                            |  20 |  20 |  60 |  40 |  40 |  10 |  60 |  80 |  10 |
