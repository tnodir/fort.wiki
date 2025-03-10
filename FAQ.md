### Fort Firewall fails to install due to a missing DLL

Install the [latest Visual C++ x86 redistributable packages](https://github.com/tnodir/fort#system-requirements).

***

### Why doesn't Fort Firewall block any programs after installation?

Fort Firewall is in [`Auto-Learn`](https://github.com/tnodir/fort/wiki/User-Guide#by-default-the-fort-firewall-operates-in-auto-learn-mode) mode after installation.

You need to change a `Filter mode` to `Block, if not allowed`. And review the automatically allowed applications in the Programs window.

This initial behavior is for when you install it on a remote computer, so that the connection is not automatically blocked.

Inspect the allowed Connection's Reason in the Statistics window after enabling the Options: Statistics: "Collect allowed connections" flag.

Or use [System Informer](https://github.com/winsiderss/systeminformer) program's "Firewall" tab to check allowed connections.

***

### Why are all my programs blocked when I use Fort Firewall?

Make sure that you allowed a "DNSCache" service in the Programs window. (You have to make the "DNSCache" service trackable in the Programs: Services window, if the service was not alerted.)

Inspect the blocked Connection's Reason in the Statistics window after enabling the Options: Statistics: "Collect blocked connections" flag.

Or use [System Informer](https://github.com/winsiderss/systeminformer) program's "Firewall" tab to check blocked connections.

***

### Do I need to / Should I have - Windows Firewall (Microsoft Defender Firewall) enabled and running together with Fort Firewall?

You do not need to keep the Windows Firewall (WF) enabled and running together with Fort Firewall.

Fort Firewall can not register in Security Center, so you will get a warning with disabled WF.

If you disable the WF, then consider the Options: "Self Protection" flags.

Also you do not need to disable the Windows Firewall - Fort Firewall will work fine with it.

But if you block some program in WF, then it'll be blocked anyway, even if you allow it in Fort Firewall.

***

### Why does my program fail with error "Error 0x00000005: Access is denied" when I use Fort Firewall?

When you set a "Kill Process" action to some program, then you'll get this error on its launching.

***

### Limitations of the 32-bit version of Fort Firewall

- `Dark Mode` is not supported.
- Qt 6.1 used and can not be updated.

***

### Where does Fort Firewall store its settings?

For a recommended installation with "Windows Service":
- `C:\ProgramData\Fort Firewall\`
- `C:\Users\[USER-NAME]\AppData\Local\Fort Firewall\`

***

### What does the "Make trackable" button do in Services?

It modifies the selected Service's settings in the registry "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\\\<SERVICE-NAME\>":
- changes the "Type" value to "16" (Own Process),
- adds "-s \<SERVICE-NAME\>" argument to "ImagePath" value,
- stores old "Type" & "ImagePath" values into "_Fort*" values.

For the new values to take effect, you must restart the services that have been changed or restart the computer.

(Some services already run with "-s \<SERVICE-NAME\>" argument by `SvcHost.exe`, so it's not necessary to make them explicitly traceable).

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
