Fort Firewall is a user-friendly yet advanced security tool for Windows 7 and above.
It offers easy-to-use protection for beginners and customizable options for experienced users.

***

### Own kernel

Fort Firewall employs its own kernel driver, which is based on the Windows Filtering Platform (WFP). WFP is a set of system services and APIs provided by Microsoft that allows developers to create network filtering applications for Windows.

By using its own kernel driver based on WFP, Fort Firewall can efficiently and securely filter network traffic, ensuring high performance and reliability. This approach provides a solid foundation for Fort Firewall's advanced features and enables seamless integration with the Windows operating system.

***

### Filtering logic

The order of the checks, from the loopback and the Filter Mode to the programs' Rules, Zones and Proxies, is in the [User Guide: How Fort decides](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#how-fort-decides). To check a connection without making it, use the Filter Simulator (tray menu: Statistics ▸ Filter Simulator).

***

### Connections logging logic

1) If the Options: Statistics: "Collect ... connections" is off, then _**DO NOT LOG**_
2) If the Program: More: "Collect ... connections" is off, then _**DO NOT LOG**_
3) If the Rule: "Collect ... connections" is off and the filter does not have "LOG" option, then _**DO NOT LOG**_
4) If the Rule: "Collect ... connections" is on and the filter has "NOLOG" option, then _**DO NOT LOG**_
5) Else _**LOG**_ the connection

***

### Command-line parameters

`FortFirewall.exe -c <command> ... [-o <output-file>]` controls the running instance: programs, rules, groups, zones, proxies, the DNS Forwarder, `report` commands and more. The commands, their keys, the output's format and the exit codes are in the [User Guide: Command line](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#command-line).

***

### Keyboard Shortcuts, SvcHost.exe service names

The hot keys and the tray's actions are set in Options ▸ Interface (see the [Interface tab](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#interface-tab)). The `svchost.exe` services are handled by [Windows services](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#windows-services).

***

### Custom icons

With the ability to add your own custom icons, Fort Firewall allows you to personalize the look and feel of your firewall.
See the [details](https://github.com/tnodir/fort/wiki/Custom-icons).

![image](https://user-images.githubusercontent.com/77551811/237059665-091c7109-9bb7-49f5-b8a0-8787a53174f4.png)

***

### Portability

A portable installation keeps its data next to the program (for a USB stick), but the driver is still installed on the host system and needs Administrator rights. See the [User Guide: Portable mode](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#portable-mode).

***

### Password Protection

Protects the settings from unauthorized changes, see the [User Guide: Password](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#password). To remove a forgotten password, edit `FortFirewall.ini` to remove the `passwordHash=` line and remove the `HKLM\SOFTWARE\Fort Firewall\passwordHash` key from the Registry.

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
 Domain names in network rules                               |  +  |  +  |  +  |  -  |  -  |  -  |  -  |  +  |  -  |
 Pause connection on notification                            |  +  |  +  |  +  |  -  |  -  |  -  |  -  |  -  |  -  |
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
