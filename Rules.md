# Introduction

## Overview of the Rules

Rules are for defining network rules for applications and global rules.

### Application Rules

You can set a rule per app, and add different preset rules to the app rule.

If app's action is "Block", then it will be blocked immediately.

If app's action is "Allow" (or "Ask"), then you can set various restrictions before allowing it.

So because of some restrictions the app's connection will be blocked. If no restriction applied, then the app's connection will be allowed (or asked: paused till the user's decision, see the [User Guide: Ask to Connect](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#ask-to-connect)).

### Global Rules

You can also create Global Rules, applied before or after Application Rules.

# Syntax of Rules

## Basic syntax

- Rule's text can contain Filters, separated with new line or vertical line `|`
- Filter can contain Filter Functions, separated with `:`
- Filter can contain Sub-Filters, wrapped by `{` and `}`
- Filter Function can contain optional name and values
- Filter Function's values can be wrapped by `(` and `)`, separated with `,` or new line
- Filter Function can be negated by `!`
- Use `=` to check local port/ip is equal to remote one
- Use `#` to comment a line

Example:
```
104.21.5.235:udp(443)
172.67.154.192:udp(443)
```
This rule has 2 filters.

Example:
```
104.21.5.235:{
    udp(443) # HTTPS
    tcp(80):dir(in) # Inbound HTTP
}
```
This rule has 1 filter with several functions:
- the IP should be "104.21.5.235"
- AND ( the Port should be UDP 443 OR (TCP 80 AND incoming) )

Example:
```
1.1.1.1: !{ port(80):dir(out) }
```
Address 1.1.1.1 AND NOT (port 80 AND outgoing).

It's more effective to use values list in one filter function, than several filters:
```
(
1.1.1.1
2.2.2.2
3.3.3.3
):(80, 443)
```

### Possible Filter Function names

- "ip": `ip(1.1.1.1, 2.2.2.2/16, [::1])`
  First filter's name is "ip" by default.
- "port": `port(53, 80, HTTPS, 1024-3000)`
  IP address's next filter's name is "port" by default.
- "local_ip"
- "local_port"
- "proto" or "protocol": `proto(TCP, UDP, ICMP, ICMPv6, 97, 100-140)`
- "icmp_type": `icmp_type(8, 10-18)`
- "icmp_code": `icmp_code(0-9)`
- "ip_ver" or "ip_version": `ip_ver(6)`
- "dir" or "direction": `dir(IN, OUT)`
- "zones": `zones()` or `zones(RESULT)`, `zones(ACCEPTED)`, `zones(REJECTED)`
  Available when "Inline Zones" ticked on.
- "area": predefined network areas `area(LOCALHOST, LAN, INET, INTERNET)`
- "country": remote address's country by ISO 3166-1 alpha-2 codes `country(RU, KZ)`
  `ZZ` is an address unknown to the countries' database, also a private one (use `area(LAN)` for the local network).
  Needs the database downloaded by the "Countries Downloader" task in Options ▸ Schedule: without it no country matches (and `!country(...)` matches any address).
  Its next filter's name is "port" by default: `country(FR, KZ):443`.
- "path": path of the process of the connection itself `path(**\ssh.exe, **\tools\**)`
  For a child process of a Program with "Apply to child processes" it is the child's own path, for a `svchost` service it is `\svchost\<name>`.
  Masks as in the wildcard Programs: `*` within a folder, `**` across folders; no `^` prefix and no environment variables. Case-insensitive, `/` is the same as `\`.
  A value with spaces or the Rule text's symbols (`:`, `,`, brackets, `#`…) is put in quotes, inside the filter's brackets only and without escaping: `path("C:\Program Files (x86)\App\*.exe", **\ssh.exe)`.
  The "Process Path" field of the filters dialog is inserted as is: type the quotes by hand.
- "profile": network interface's profile `profile(PUBLIC)`, `profile(PRIVATE)`, `profile(DOMAIN)`
  One value per function: use several filters (lines) for several profiles.
- "act" or "action": `action(ALLOW)`, `action(BLOCK)`, `action(ASK)`, `action(DROP)`
  The filter's own action, instead of the rule's one. `ASK` pauses the connection till the user's decision. `DROP` blocks silently (the packet is absorbed).
- "opt" or "option": `option(LOG, NOLOG, ALERT)`
- "tcp": `tcp(...)` is optimized sugar for `{ proto(TCP):port(...) }`
- "udp": `udp(...)` is optimized sugar for `{ proto(UDP):port(...) }`

# Rule's settings

## "Exclusive" Rule

You can turn on the Rule's "Exclusive" flag to skip the rule's preset rules, when the rule's filters is blocked. The flag is effective, when the Rule is Allowed only.

Example: Allowed Exclusive Rule with text "profile(PUBLIC)" and its presets. When current network profile is not Public (but Private or Domain), then the Rule will not be processed.

## "Terminating Rule"

You can turn on the Rule's "Terminating Rule" flag to set mandatory action (Allow, Block, Ask or Drop, optionally with Alert), when no other filters or preset rules triggered.

So a Terminating Rule always decides a connection: nothing after it is checked.

### Terminating Rule of the Program's Network Filters

The Edit Program dialog's "Network Filters" tab has its own filters list and "Terminating Rule". They work as an additional rule of the program, checked after the program's Rule:

1) The Rules of the program's Groups, then the program's Rule (from the Edit Rule dialog)
2) The program's Network Filters: the first matching filter decides
3) The Network Filters' Terminating Rule, if set
4) Global Rules, applied after App Rules
5) The program's action (Allow or Ask)

The first step that decides wins. So:
- If the program's Rule has the Terminating Rule, then the program's Network Filters are never checked: use the Terminating Rule in one of them only.
- If the program's Network Filters have the Terminating Rule, then the Global Rules after App Rules are not checked for the program.

## Limits

- rules max count = 1024
- global rules max count = 64
- rule's preset sub-rules max count = 32
- rule's preset sub-rules max depth count = 8 (max level of preset sub-rules)
- rule filters' max depth count = 7 (max level of {{{...}}})

# Rule's filtering logic

If no Rule's filters or sub-rules are applied for a connection, then the default action will be used.

1) If **rule** is disabled, then _**IGNORE**_

2) If **rule** has Zones and **address** is filtered by Zones, then remember _**Zone-Or-Filter**_
3) Else if **rule** has Filters and **connection** is filtered by Filters, then remember _**Zone-Or-Filter**_

4) If **rule** is Exclusive and **rule's** action is Allow:
    - If _**Zone-Or-Filter**_ is **not** applied, then _**IGNORE**_
5) Else if _**Zone-Or-Filter**_ is applied, then _**APPLY**_

6) If **rule** has Preset Rules and any of them is [filtered](#rules-filtering-logic), then _**APPLY**_

7) If **rule** has Terminating Rule, then _**APPLY**_

# Global Rule's processing order

The global rules are processed in the same order as shown in the Rules window, i.e. by `name` field.

You can name the global rules like "01 Allow Some", "02 Block Some", ...

# Testing and managing Rules

- Use the Filter Simulator (tray menu: Statistics ▸ Filter Simulator) to check, which Rule decides on a connection. A connection's context menu in the Connections window opens it with the connection's data.
- Use the "Copy as Filter" in the Connections window's context menu to get a filter's text for a connection.
- Use the command line to manage a Rule or to edit its text in a file (the Rule is found by its exact name; see the User Guide's [Command line](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#command-line) for the keys):
```
FortFirewall.exe -c rule on|off|report <rule-name>
FortFirewall.exe -c rule add <rule-name> <file-path> [<key>=<value>...]
FortFirewall.exe -c rule get <rule-name>
FortFirewall.exe -c rule set <rule-name> <key>=<value>...
FortFirewall.exe -c rule del <rule-name>
FortFirewall.exe -c rule get-text <rule-name> <file-path>
FortFirewall.exe -c rule set-text <rule-name> <file-path>
FortFirewall.exe -c simulate <app-path> <remote-ip> [<key>=<value>...]
```

# Examples

## How to allow an Application, but only specific IP and port

### Allow the app to connect only to 1.2.3.4 address and 9100 port

- create allowing App Rule named "Allow App to only some"
- add the following text to filters field:
```
1.2.3.4:9100
```
- tick on the "Terminating Rule" and select "Block". So any connections will be blocked, when the filters are not applied.

The logic here:
- if some filter is applied to connection, then allow it
- otherwise block it, as terminating

Caveat:
- if you don't tick on the "Terminating Rule", then all connections will be allowed

### Block all connections of the app except only 1.2.3.4 address and 9100 port

- create blocking App Rule named "Block App except some"
- add the following text to filters field:
```
!{
1.2.3.4:9100
}
```

The logic here:
- if some filter is applied to connection, then block it
- otherwise allow it, as default app's action

## How to setup a Kill-Switch for NekoBox

The "Kill-Switch" means that programs should connect to Internet via NekoBox, when it's working.
But when NekoBox is not working, then programs should be blocked.

### About NekoBox in TUN mode

- "172.19.*" addresses added to routing table:

```
> route print
===========================================================================
Interface List
  8...........................sing-tun Tunnel
...
  1...........................Software Loopback Interface 1
===========================================================================

IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
...
       172.19.0.0  255.255.255.240         On-link        172.19.0.1    256
       172.19.0.1  255.255.255.255         On-link        172.19.0.1    256
      172.19.0.15  255.255.255.255         On-link        172.19.0.1    256
...
```

- Programs connect to Internet via "172.19.*" addresses:

![fort-conn](https://github.com/user-attachments/assets/5d4b763d-670e-4f6c-a75e-9502eebd9ec3)

### How to configure Kill-Switch in Fort Firewall for NekoBox (TUN or Proxy mode)

- For Proxy mode tick on the Options: IP Addresses: Local Area Network: "Filter Local Addresses (127.0.0.0/8)" and the "Filter Local Network" flags

- Create Global Rule, applied **after** App Rules, to Block connections when local address is `192.168.*`:

![fort-block](https://github.com/user-attachments/assets/ed725047-184e-4e78-8e98-5c06844b432d)

- Create App Rule to Allow connections when local address is `192.168.*`:

![fort-allow](https://github.com/user-attachments/assets/a49988fc-dcdf-4bb2-a37f-e7d0a30be6ff)

- Set the App Rule to `nekobox_core.exe`

### How to configure Kill-Switch in Fort Firewall for NekoBox (TUN mode)

- Create Global Rule, applied **before** App Rules, to Allow connections when local address is `172.19.*`:

![fort-global-allow](https://github.com/user-attachments/assets/2c1fced5-4bce-424e-aabd-d99623849817)

- Create Global Rule, applied **after** App Rules, to Block connections when local address is **not** `172.19.*`:

![fort-global-block](https://github.com/user-attachments/assets/bc01b40e-090d-42fc-a727-67c924ee66a1)

- Create App Rule to Allow connections when local address is **not** `172.19.*`:

![fort-allow](https://github.com/user-attachments/assets/9b41c229-d72d-45fe-a08d-a085bff27c42)

- Set the App Rule to `nekobox_core.exe`:

![fort-nekobox](https://github.com/user-attachments/assets/bc0d09f1-731f-4d07-b543-0bfe939b7bd0)

