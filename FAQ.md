### Fort Firewall 3.21.0 or older fails to start due to a missing DLL

These versions need the latest *Microsoft Visual C++ Redistributable* for the installer's architecture: [x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) · [x86](https://aka.ms/vs/17/release/vc_redist.x86.exe) · [ARM64](https://aka.ms/vs/17/release/vc_redist.arm64.exe). The x86 installer needs the x86 one, even on 64-bit Windows. Newer versions don't need it.

***

### Why are all/some my programs blocked when I use Fort Firewall?

Make sure that you allowed a "DNSCache" service in the Programs window. (You have to make the "DNSCache" service trackable in the Services window (tray menu: Options ▸ Services), if the service was not alerted.)

Inspect the blocked Connection's Reason in the Connections window (tray menu: Statistics ▸ Connections) after enabling the Options: Statistics: "Collect blocked connections" flag.

Use the Filter Simulator (tray menu: Statistics ▸ Filter Simulator, or a connection's context menu in the Connections window) to check what Fort decides on a connection and why.

Or use [System Informer](https://systeminformer.io) program's "Firewall" tab to check blocked connections.

***

### Why does Fort ask to connect the "Dnscache" service to my router's port 53 with "Filter DNS" on?

The system's DNS queries go past Fort's DNS Forwarder: with "Filter DNS" working, the DNS Client ("Dnscache") sends them to the forwarder on `127.0.0.1`, a loopback connection, which is allowed without asking, and only Fort's Service connects to the upstream DNS servers.

Check the warning at the bottom of the Options: DNS tab, or the `FortFirewall.exe -c dns report` command: e.g. the rule of the Name Resolution Policy Table is overridden by the Group Policy's rules, **Redirect the system's DNS queries by an NRPT rule** is off and the adapters' DNS servers aren't set to `127.0.0.1` and `::1`, or the connections to port 53 of the loopback are blocked by a VPN. On Windows 7 the DNS Client ignores this rule: set the network adapters' DNS servers to `127.0.0.1`, see [Point the adapters' DNS servers to Fort](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#point-the-adapters-dns-servers-to-fort).

***

### Why does not Fort Firewall block any/some programs?

Fort Firewall is in [`Auto-Learn`](https://github.com/tnodir/fort/wiki/User-Guide#by-default-the-fort-firewall-operates-in-auto-learn-mode) mode after installation.
You have to change a `Filter mode` to `Block, if not allowed`. And review the automatically allowed applications in the Programs window.

LAN & LocalHost addresses are not blocked by default. See the Options: IP Addresses: Local Area Network: "Filter Local Addresses" & "Filter Local Network" flags.

Inspect the allowed Connection's Reason in the Connections window (tray menu: Statistics ▸ Connections) after enabling the Options: Statistics: "Collect allowed connections" flag.

Or use [System Informer](https://systeminformer.io) program's "Firewall" tab to check allowed connections.

***

### Why does a blocked browser still have Internet access with a VPN/proxy client (Throne, v2rayN, Clash, etc.)?

In the "System Proxy" mode such a client runs a local proxy (e.g. on `127.0.0.1:2080`) and sets it as the Windows system proxy. The browser and other programs using the system proxy connect only to the LocalHost, and the client connects to the Internet instead of them. The LocalHost connections are allowed and not logged by default, so Fort neither shows nor blocks these programs.

- Turn off the client's "System Proxy" mode and use only its "TUN" mode: the programs connect to the real addresses, so Fort filters them as usual. With both modes on, the browser still uses the local proxy.
- Or turn on both the Options: IP Addresses: Local Area Network: "Filter Local Addresses" & "Filter Local Network" flags: the blocked programs can't connect to the local proxy then. All the LocalHost and LAN connections are filtered too, so allow the client and the other programs which need them.

***

### Why is the Programs window empty after restarting the computer?

Check your cleaner and antivirus software and exclude Fort's files from them.

***

### Why is an allowed program in Fort Firewall blocked when using another firewall?

All firewalls use [Windows Filtering Platform](https://github.com/tnodir/fort/wiki/FAQ#what-is-a-windows-filtering-platform).

If a program is blocked by any firewall, then it'll be blocked anyway - even if you allow it by other firewalls.

Use [System Informer](https://systeminformer.io) program's "Firewall" tab to check blocked connections.

***

### Do I need to / Should I have - Windows Firewall (Microsoft Defender Firewall) enabled and running together with Fort Firewall?

You do not need to keep the Windows Firewall (WF) enabled and running together with Fort Firewall.

Fort Firewall can not register in Security Center, so you will get a warning with disabled WF.

If you disable the WF, then consider the Options: "Self Protection" flags.

Also you do not need to disable the Windows Firewall - Fort Firewall will work fine with it.

But if you block some program in WF, then it'll be blocked anyway, even if you allow it in Fort Firewall.

***

### Limitations of the 32-bit version of Fort Firewall

- The **Dark** theme works only with the **Fusion** style; the **System** theme stays light.
- Qt 6.1 used and can not be updated.
- DNS over HTTP/3 (the `h3://` DNS servers) isn't supported.

***

### Where does Fort Firewall store its settings?

For a recommended installation with "Windows Service":
- `C:\ProgramData\Fort Firewall\`
- `C:\Users\[USER-NAME]\AppData\Local\Fort Firewall\`

***

### What is the `.exe.sig` file next to an installer in Releases?

It is the installer's GnuPG signature. It isn't needed to install or run Fort Firewall: it only lets you check that the installer was built by the author and wasn't modified.

To check it, import the public key [0xC45C857C.asc](https://github.com/tnodir/fort/blob/master/deploy/keys/0xC45C857C.asc) (fingerprint `BDD3 C1AF 7A4D C449 DFCE 7C91 15DC 0F6D C45C 857C`) and verify the installer by its signature, e.g.:
```
gpg --import 0xC45C857C.asc
gpg --verify FortFirewall-3.21.8-windows10-x86_64.exe.sig FortFirewall-3.21.8-windows10-x86_64.exe
```

***

### What does the "Make trackable" button do in Services?

Fort Firewall can't identify services running in a shared group process.
Only services running in the own process can be identified.

The "Make trackable" button modifies the selected Service's settings in the registry "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\\\<SERVICE-NAME\>":
- changes the "Type" value to "16" (Own Process),
- adds "-s \<SERVICE-NAME\>" argument to "ImagePath" value,
- stores old "Type" & "ImagePath" values into "_Fort*" values.

For the new values to take effect, you must restart the services that have been changed or restart the computer.

(Some services already run with "-s \<SERVICE-NAME\>" argument by `SvcHost.exe`, so it's not necessary to make them explicitly traceable).

Also see [NetLimiter Docs](https://netlimiter.com/docs/basic-concepts/filters/system-services-and-windows-store-apps): "Forcing services to be visible".

***

### What is a Windows Filtering Platform?

The Windows Filtering Platform (WFP) is a set of API and system services to create applications that can filter and modify TCP/IP packets, monitor or filter network connections, and enforce security policies on network traffic.

WFP is configured by installing providers of filter rules: [WFP Architecture](https://docs.microsoft.com/en-us/windows/win32/fwp/windows-filtering-platform-architecture-overview).

All firewalls (based on WFP) use a filter provider: the default Windows Firewall's provider or a custom one.

```
For example, WFC and Glasswire use Windows Firewall's default provider.
But SimpleWall and TinyWall use their own provider.
```

There is a [Filter Arbitration](https://docs.microsoft.com/en-us/windows/win32/fwp/filter-arbitration) mechanism to process multiple providers in WFP.

In addition, firewalls can use the standard WFP filtering mechanism or a custom mechanism using a custom kernel driver - [Callout driver](https://docs.microsoft.com/en-us/windows-hardware/drivers/network/callout-driver-programming-considerations).

```
Therefore, some firewalls use their own drivers for flexible filtering.
For example, Fort Firewall, NetLimiter and Portmaster.
```
