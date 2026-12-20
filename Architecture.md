### Driver

Driver is mandatory to work the firewall properly.
It uses the [WFP](https://en.wikipedia.org/wiki/Windows_Filtering_Platform) to work as "Callout" kernel-mode driver.
It doesn't use the standard WFP's "Filtering engine", but implements own engine for flexible custom filtering.

Driver is active when there is a running Service in background or UI Program.

Driver works with `Local System` (`Administrator`) privileges.

### Service (Optional)

Fort Firewall can be configured to run as a Service in background by the installer's "Windows Service" option or via the Installation window (My Fort: Window ▸ Installation): Windows Service (without Administrator rights it asks for them).
Service controls the Driver, the Database and settings processing from the UI Program.

Service works with `Local System` (`Administrator`) privileges.

The Service also runs the services the programs need while no UI Program is open:

- the DNS Forwarder (**Filter DNS**), which resolves the names by the upstream DNS servers, matches the names of the Hosts Zones and the Block Zones, and can send a program's queries through its proxy;
- the proxy relay (**Proxy Enabled**), the local server that passes the programs' redirected connections to their proxies. Without a Service, the UI Program runs it.

### UI Program

UI Program is used to configure the firewall.

UI Program works with current user privileges.

### Roles of the executable

`FortFirewall.exe` is one executable with several roles:

- the **Service**: owns the Driver and the databases, has no windows;
- the **UI Program** (tray and windows): with a Service it is a client of it, and asks it to apply every change; without a Service it does the Service's work itself, so it is the master;
- the **control client**: a `-c <command>` run, see the User Guide's [Command line](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#command-line). It passes the command to the running instance (the UI Program first) and exits.

The clients talk to the Service by a local IPC channel; the Service's settings, programs and rules are shown in the UI Program as the Service has them.

---
If there is no installed Service, then the UI Program can control the Driver and other settings processing if properly configured by [registry setting](https://github.com/tnodir/fort/wiki/Building#running-without-service-and-admin-rights).