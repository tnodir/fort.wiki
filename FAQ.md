### Why doesn't Fort Firewall block any programs after installation?

Fort Firewall is in [`Auto-Learn`](https://github.com/tnodir/fort/wiki/User-Guide#by-default-the-fort-firewall-operates-in-auto-learn-mode) mode after installation.

You need to change a `Filter mode` to `Block, if not allowed`. And review the automatically allowed applications in the Programs window.

This initial behavior is for when you install it on a remote computer, so that the connection is not automatically blocked.

***

### Why are all my programs blocked when I use Fort Firewall?

You can check Blocked Connections in the Statistics window.

Or use [System Informer](https://github.com/winsiderss/systeminformer) program's "Firewall" tab to check blocked connections.

***

### Fort Firewall fails to install due to a missing DLL

Install the [latest Visual C++ x86 redistributable package](https://aka.ms/vs/17/release/vc_redist.x86.exe).

***

### Limitations of the 32-bit version of Fort Firewall

- `Dark Mode` is not supported.

***

### Limitations of the "Apply same rules to child processes" option

The "Apply the same rules to child processes" option only affects new processes, so you need to restart a program after changing its options.

***

### What is the difference between "Internet Addresses" and "Allowed Internet Addresses" on the "IP Addresses" tab?

1. All FW rules apply to "Internet Addresses" only.
LAN addresses are allowed immediately by the FW and are not checked by application groups or speed limiter.

For example here you can describe Internet addresses as:
- "Include All" addresses,
- but exclude 127.0.0.0/8, 192.168.0.0/16.

2. "Allowed Internet Addresses" may be used for example:
- to block only some addresses:
    - "Include All" addresses,
    - but exclude facebook.com: "31.13.72.36".
- to allow only some addresses:
    - "Exclude All" addresses,
    - but include wikipedia.com: "91.198.174.192".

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
