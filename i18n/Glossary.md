# Glossary

The English terms of Fort Firewall's user interface and their meaning, for the translators. The pages of the languages below give the terms' translations and the languages' style. See [Translation](Translation) for editing the `.ts` files.

## Rules

- Use the glossary's translation of a term everywhere: in the labels, buttons, hints and messages, inflected as the language needs.
- Don't change a glossary's term silently: change it on the language's page and in all the strings of its `.ts` file together, in one pull request.
- A term quoted in a string, e.g. *Blocked by "Ask to Connect"*, is quoted by the same translation as its label, so the user finds the label.
- Fort's entities (Group, Zone, Rule, Speed Limit, Time Period…) are capitalized in the middle of a sentence where the source capitalizes them, unless the language's rules forbid it.
- Keep the placeholders (`%1`, `%2`), the HTML tags, a label's trailing colon and the end punctuation of the source.
- Not translated: the product's name Fort Firewall, the protocols (TCP, UDP, ICMP, DNS over TLS, DNS over HTTPS, DNS over HTTP/3), the downloaded Zones' names (WindowsSpyBlocker, FireHOL Level-1, TAS-IX, GitHub Meta, AWS IP Ranges, OISD Big, StevenBlack Hosts, HaGeZi Microsoft Tracker, OISD NSFW Small, Sinfonietta Gambling), the rule text's filters (`host()`, `zones`), the command line's options.

## Languages

| Language | Glossary | Strings |
|---|---|---|
| Arabic | [Glossary-ar](Glossary-ar) | `src/ui/i18n/i18n_ar.ts` |
| German | [Glossary-de](Glossary-de) | `src/ui/i18n/i18n_de.ts` |
| Spanish | [Glossary-es](Glossary-es) | `src/ui/i18n/i18n_es.ts` |
| Persian | [Glossary-fa](Glossary-fa) | `src/ui/i18n/i18n_fa.ts` |
| French | [Glossary-fr](Glossary-fr) | `src/ui/i18n/i18n_fr.ts` |
| Italian | [Glossary-it](Glossary-it) | `src/ui/i18n/i18n_it.ts` |
| Japanese | [Glossary-ja](Glossary-ja) | `src/ui/i18n/i18n_ja.ts` |
| Korean | [Glossary-ko](Glossary-ko) | `src/ui/i18n/i18n_ko.ts` |
| Polish | [Glossary-pl](Glossary-pl) | `src/ui/i18n/i18n_pl.ts` |
| Portuguese (Brazil) | [Glossary-pt_BR](Glossary-pt_BR) | `src/ui/i18n/i18n_pt_BR.ts` |
| Romanian | [Glossary-ro](Glossary-ro) | `src/ui/i18n/i18n_ro.ts` |
| Russian | [Glossary-ru](Glossary-ru) | `src/ui/i18n/i18n_ru.ts` |
| Slovenian | [Glossary-sl](Glossary-sl) | `src/ui/i18n/i18n_sl.ts` |
| Turkish | [Glossary-tr](Glossary-tr) | `src/ui/i18n/i18n_tr.ts` |
| Vietnamese | [Glossary-vi](Glossary-vi) | `src/ui/i18n/i18n_vi.ts` |
| Chinese (Simplified) | [Glossary-zh_CN](Glossary-zh_CN) | `src/ui/i18n/i18n_zh_CN.ts` |

## Filtering

| Term | Meaning |
|---|---|
| [Filter Enabled](Fort-Firewall-User-Guide#how-fort-decides) | The main switch of the filtering: when off, all connections are allowed. |
| [Filter Mode](Fort-Firewall-User-Guide#filter-modes) | How the connections of the programs not yet in the Programs list are decided. |
| [Auto-Learn](Fort-Firewall-User-Guide#filter-modes) | Filter Mode: unknown programs are allowed and added to the list with an alert mark. |
| [Ask to Connect](Fort-Firewall-User-Guide#ask-to-connect) | Filter Mode, also the feature behind the Ask action: a connection is paused till the user allows or blocks it. Quoted in the connections' reasons, e.g. *Blocked by "Ask to Connect"*. |
| [Block, if not allowed](Fort-Firewall-User-Guide#filter-modes) | Filter Mode: unknown programs are blocked. |
| [Allow, if not blocked](Fort-Firewall-User-Guide#filter-modes) | Filter Mode: unknown programs are allowed. |
| [Ignore, if not blocked or allowed](Fort-Firewall-User-Guide#filter-modes) | Filter Mode: unknown programs are left to other firewalls. |
| [Block Traffic](Fort-Firewall-User-Guide#how-fort-decides) | The tray menu and option blocking the traffic of all programs, before any other check. |
| [No Block](Fort-Firewall-User-Guide#how-fort-decides) | Block Traffic mode: nothing is blocked by it. |
| [Block All Traffic (incl. Localhost)](Fort-Firewall-User-Guide#how-fort-decides) | Block Traffic mode. |
| [Block Internet Traffic](Fort-Firewall-User-Guide#how-fort-decides) | Block Traffic mode; also a program's **Block: Internet** in the Programs list. |
| [Block LAN Traffic](Fort-Firewall-User-Guide#how-fort-decides) | Block Traffic mode. |

## Actions and alerts

| Term | Meaning |
|---|---|
| [Allow](Fort-Firewall-User-Guide#programs) | Action of a program, a Rule or a filter. A button: a verb. The quick button in Edit Program has a text of its own: abbreviate a long translation there. |
| [Block](Fort-Firewall-User-Guide#programs) | Action, as **Allow**. |
| [Ask](Fort-Firewall-User-Guide#ask-to-connect) | Action: the connection is paused till the user's decision (Ask to Connect). |
| [Drop](Fort-Firewall-User-Guide#filter-dialog) | Action: the connection is blocked silently, without a response. |
| [Kill Process](Fort-Firewall-User-Guide#programs) | Program's action: the program is stopped from starting. |
| [Alert](Fort-Firewall-User-Guide#alerts) | A mark of a program waiting for the user's decision; also a filter's option marking its program. |
| [Alerts](Fort-Firewall-User-Guide#alerts) | The alerted programs (the Programs window's filter). |
| [Alert Program](Fort-Firewall-User-Guide#alerts) | The window asking about the alerted program: the Edit Program dialog's variant. |
| [Alerted only](Fort-Firewall-User-Guide#statistics-tab) | Collect only the connections of the alerted programs. |
| [Snooze Alerts](Fort-Firewall-User-Guide#alerts) | Don't open the Alert Program window by itself for a while. |
| [Paused Connections](Fort-Firewall-User-Guide#ask-to-connect) | The connections waiting for the user's decision (Ask to Connect), and their window. |
| [Allow once](Fort-Firewall-User-Guide#ask-to-connect) | Allow only this paused connection. |
| [Block once](Fort-Firewall-User-Guide#ask-to-connect) | Block only this paused connection. |
| [Allow Process](Fort-Firewall-User-Guide#ask-to-connect) | Allow the connection's process (not the program) till it exits. |
| [Allowed](Fort-Firewall-User-Guide#connections) | A connection's state in the Connections list. |
| [Blocked](Fort-Firewall-User-Guide#connections) | A connection's state in the Connections list. |
| [Inherited](Fort-Firewall-User-Guide#rules-inheritance) | A connection decided by the parent process's program (Rules inheritance). |

## Programs

| Term | Meaning |
|---|---|
| [Program](Fort-Firewall-User-Guide#programs) | An entry of the Programs list: a file path or Wildcard Paths, with an action and settings. |
| [Programs](Fort-Firewall-User-Guide#programs-window) | The Programs list and its window. |
| [Wildcard Paths](Fort-Firewall-User-Guide#wildcard-paths) | The path patterns of a wildcard program entry ("Wildcard" alone in **Add Wildcard**, **Edit Wildcard**). |
| [Network Filters](Fort-Firewall-User-Guide#network-filters-tab) | A program's own filters of connections, checked before its Rules (the Edit Program dialog's tab). |
| [Parked](Fort-Firewall-User-Guide#more-tab) | A program never purged as obsolete. |
| [Purge Obsolete](Fort-Firewall-User-Guide#programs-window) | Remove the programs whose files no longer exist. |

## Groups, Zones, Rules

| Term | Meaning |
|---|---|
| [Group](Fort-Firewall-User-Guide#groups) | A shared on/off switch of programs, optionally by a Time Period and with a Rule. |
| [Groups](Fort-Firewall-User-Guide#groups) | Plural of **Group**; the Groups window. |
| [Exclusive](Fort-Firewall-User-Guide#groups) | Group's flag: the programs with exclusive Groups are enabled only while one of those is active. |
| [Zone](Fort-Firewall-User-Guide#zones) | A named list of addresses, typed in or downloaded. |
| [Zones](Fort-Firewall-User-Guide#zones) | Plural of **Zone**; the Zones window. |
| [Inline Zones](Fort-Firewall-User-Guide#where-zones-are-used) | Rule's flag: its Zones are checked only by the `zones` filter of its text. |
| [Hosts Zones](Fort-Firewall-User-Guide#hosts-zones) | The Zones of host names (not addresses): their addresses are added from the DNS answers. |
| [Usages](Fort-Firewall-User-Guide#where-zones-are-used) | The Zone's and the Rule's dialog tab listing where it is used. |
| [Rule](Fort-Firewall-User-Guide#rules) | A named network rule: an action, Zones, a rule text and Preset Rules. |
| [Rules](Fort-Firewall-User-Guide#rules) | Plural of **Rule**; the Rules window and a program's tab. |
| [Application Rules](Fort-Firewall-User-Guide#rules) | The Rules selected by Programs and Groups ("App Rules" for short). |
| [Preset Rules](Fort-Firewall-User-Guide#rules) | The Rules used as building blocks of other Rules; the default ones come with the program. |
| [Global Rules, applied before App Rules](Fort-Firewall-User-Guide#rules) | The Rules applied to all connections before the programs' ones. |
| [Global Rules, applied after App Rules](Fort-Firewall-User-Guide#rules) | The Rules applied to the connections still undecided. |
| [Terminating Rule](Fort-Firewall-User-Guide#rules-tab) | The action applied when nothing else of a Rule (or a program) matched; it ends the further checks. |
| [Speed Limit](Fort-Firewall-User-Guide#speed-limits) | A one-direction bandwidth limit of programs. |
| [Speed Limits](Fort-Firewall-User-Guide#speed-limits) | Plural of **Speed Limit**; the window. |
| [Time Period](Fort-Firewall-User-Guide#time-periods) | A weekly schedule: intervals of days and times when Groups, Speed Limits, Rules are active. |
| [Time Periods](Fort-Firewall-User-Guide#time-periods) | Plural of **Time Period**; the window. |
| [Intervals](Fort-Firewall-User-Guide#time-periods) | The parts of a Time Period. |

## Connections and addresses

| Term | Meaning |
|---|---|
| [Connections](Fort-Firewall-User-Guide#connections) | The logged connections and their window. |
| [Connections History](Fort-Firewall-User-Guide#connections-history) | The window of the allowed connections with their traffic, kept after they are closed; also its options in the Options' **Statistics** tab. |
| [Inbound](Fort-Firewall-User-Guide#filter-dialog) | A connection's direction ("In" for short). |
| [Outbound](Fort-Firewall-User-Guide#filter-dialog) | A connection's direction ("Out" for short). |
| [Local IP](Fort-Firewall-User-Guide#filter-dialog) | The address of this computer in a connection. |
| [Remote IP](Fort-Firewall-User-Guide#filter-dialog) | The other side's address in a connection. |
| [LAN](Fort-Firewall-User-Guide#filter-dialog) | The local network's addresses, short form. |
| [Local Area Network](Fort-Firewall-User-Guide#ip-addresses-tab) | The LAN addresses' list in **Options ▸ IP Addresses**. |
| [Internet](Fort-Firewall-User-Guide#ip-addresses-tab) | The addresses not in the LAN. |
| [Localhost](Fort-Firewall-User-Guide#filter-dialog) | This computer's loopback addresses. |
| [IP Addresses](Fort-Firewall-User-Guide#ip-addresses-tab) | The Options' tab of the LAN and Internet addresses. |
| [Network Profile](Fort-Firewall-User-Guide#filter-simulator) | The Windows network's profile: Public, Private, Domain. |
| [Filter Simulator](Fort-Firewall-User-Guide#filter-simulator) | The window showing how Fort would decide a described connection. |

## DNS

| Term | Meaning |
|---|---|
| [DNS Forwarder](Fort-Firewall-User-Guide#dns-tab) | The Service's DNS server answering the system's queries on 127.0.0.1 by the upstream DNS servers. |
| [Filter DNS](Fort-Firewall-User-Guide#dns-tab) | The option sending the system's DNS queries to the DNS Forwarder. |
| [Block Zones](Fort-Firewall-User-Guide#dns-tab) | The Hosts Zones whose names the DNS Forwarder doesn't find. |
| [Upstream DNS servers](Fort-Firewall-User-Guide#dns-tab) | The DNS servers resolving the names for the DNS Forwarder. |
| [DNS Client](Fort-Firewall-User-Guide#dns-tab) | The Windows DNS client: the system's resolver, whose answers can be collected. |

## Proxies

| Term | Meaning |
|---|---|
| Proxy | A SOCKS5 or HTTP proxy server a program's connections are redirected to; the Program's choice of one. |
| Proxies | The window listing the proxy servers. |
| Default Proxy | The proxy of the Programs set to it, chosen by the tray menu's submenu of this name or the Proxies window's "Set as Default Proxy" ("Reset Default Proxy" turns it off) and marked in the Proxies list; the Program's choice of that proxy. |
| No Proxy | The Program's choice of no proxy: its connections go directly. |
| Proxy UDP | The proxy's option redirecting the UDP traffic too (by a SOCKS5 proxy). |
| Proxy IPv6 | The proxy's option redirecting the IPv6 traffic too; off, the IPv6 connections are blocked at once and the program falls back to IPv4. |
| Proxy DNS | The proxy's option sending the Programs' DNS queries through the proxy (by TCP) to the DNS Forwarder's upstream DNS servers. |
| Filter Localhost | The proxy's option filtering the Programs' connections to the Localhost by their rules, as "Filter Local Addresses" does. |
| Proxy Enabled | The Options' switch of the redirection to the proxies. |
| Relay | Fort's local server passing the redirected connections to their proxies ("proxy relay"); its state is shown in the Proxies window. |

## Interfaces

| Term | Meaning |
|---|---|
| [Interfaces](Fort-Firewall-User-Guide#interfaces) | The window listing the network interfaces the Programs can be bound to. In the tray menu too: tell it from the Options' **Interface** tab (the user interface). |
| [Network Interface](Fort-Firewall-User-Guide#interfaces) | The Windows' network interface (a network adapter or a VPN's one) of an Interface. |
| [Any Interface](Fort-Firewall-User-Guide#interfaces) | The Program's choice of no interface: its connections go by the usual routes. |
| [Bind UDP](Fort-Firewall-User-Guide#interfaces) | The Interface's option binding the UDP traffic too. To bind: to make the connections go by the interface only. |

## Traffic

| Term | Meaning |
|---|---|
| [Traffic](Fort-Firewall-User-Guide#traffic) | The bytes sent and received; the Traffic window. |
| [Statistics](Fort-Firewall-User-Guide#statistics-tab) | The collected traffic and connections; the Options' tab. |
| [Traffic Graph](Fort-Firewall-User-Guide#traffic-graph) | The small window drawing the current speed. |
| Graph | One of the traffic graphs: the Traffic Graph or an extra one, in a window or in the taskbar. |
| Graphs | The window listing the graphs; the tray menu's submenu of them. |
| Activity | The window of the running processes and their allowed connections with the current speeds. |
| Group by Programs | The Activity window's option showing the processes under their Programs; off, they are at the top. |
| All Processes | The Activity window's option showing the processes without connections too. |
| [Quota Alert](Fort-Firewall-User-Guide#statistics-tab) | The message on exceeding the day's or month's traffic quota. |

## Application

| Term | Meaning |
|---|---|
| [My Fort](Fort-Firewall-User-Guide#my-fort-window) | The window of the Driver, the Windows Service and the integration. |
| Main Window | The window holding the other windows docked as panels, with the menu bar and the tool bar. |
| Dock to Main Window | Move a window into the Main Window as a panel (the window's menu item). |
| Undock from Main Window | Move a docked panel out of the Main Window to a window of its own (the panel's menu item). |
| Panel | A window docked into the Main Window. |
| Tool Bar | The Main Window's bar under the menu bar: the firewall's switches (Filter Enabled, Block Traffic, Filter Mode, Snooze Alerts) and the menus opening the panels. |
| Reset Layout | Gather the Main Window's panels back into one group of tabs (the Window menu's item). |
| [Fort Firewall's Service](Fort-Firewall-User-Guide#my-fort-window) | Fort's Windows service ("the Service" for short), also a connection's reason. |
| [Options](Fort-Firewall-User-Guide#options-reference) | The Options window and its first tab (not a filter's **Options:**). |
| [Services](Fort-Firewall-User-Guide#windows-services) | The Windows services' window. |
| [Make Trackable](Fort-Firewall-User-Guide#windows-services) | Run a Windows service in its own process, so Fort sees it as a program. |
| [Tray Menu](Fort-Firewall-User-Guide#tray-menu) | The menu of the tray icon. |
| Taskbar | Windows' taskbar, where a graph is shown by its **Show in taskbar**. |
| [Self Protection](Fort-Firewall-User-Guide#self-protection-options) | The options protecting Fort from being stopped. |
| Password | The password protecting Fort's windows and settings; the Main Window's **Lock** needs it (disabled with the hint **No Password**). |
| [Command Line](Fort-Firewall-User-Guide#command-line) | The Options' choice of what the control commands (`-c`) may do: one of the modes below or **Disabled**; also a process's command line in the Services window. |
| Full | The Command Line's mode allowing all the control commands. |
| [Confirmed](Fort-Firewall-User-Guide#confirmed-mode) | The Command Line's mode asking for the password on each command which changes anything (each command is to be confirmed, not "already confirmed"). |
| [Read-only](Fort-Firewall-User-Guide#read-only-mode) | The Command Line's mode allowing only the commands which change nothing. |
| [Schedule](Fort-Firewall-User-Guide#schedule-tab) | The Options' tab of the scheduled tasks (a program's **Schedule** is a verb: run its action later). |
| [Driver](Fort-Firewall-User-Guide#my-fort-window) | Fort's kernel driver. |
