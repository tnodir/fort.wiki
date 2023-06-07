# Introduction

### Brief overview of the guide
Welcome to the 'First Start' guide for our Fort Firewall. This guide will walk you through the key steps to install, configure, and maintain our firewall. You'll learn why a firewall is essential, check system compatibility, go through installation, configure settings, and ensure your system is protected. Whether you're a personal user or an IT professional, this guide aims to make the process easy and understandable.

### The importance of a firewall
A firewall is essential as it serves as a protective barrier between your network and potential cyber threats. While antivirus software may occasionally miss malware, a properly configured firewall ensures that such overlooked malware cannot communicate with the outside world or connect to command and control (C2) servers. By controlling network traffic and preventing unauthorized access, firewall safeguard against hacking attempts, viruses, and data breaches, making it an essential layer of digital protection.

### System Requirements
Supported OS versions
 Asset                  | OS      | Version           | Architectures | Description
------------------------|---------|-------------------|---------------|---------------------------------------
 \*-windows-x86.\*      | Windows | 7 SP1 and later   | x86, x64      | 32/64-bit Windows 7, 8, 8.1, 10, 11
 \*-windows10-arm64.\*  | Windows | 10 2004 and later | ARM64         | ARM64 Windows 10 2004+, 11
 \*-windows10-x86_64.\* | Windows | 10 2004 and later | x64           | 64-bit Windows 10 2004+, 11

Requirements
  - Disabled [HVCI (Core Isolation)](https://github.com/tnodir/fort/discussions/40)
  - [Visual C++ x86 (32-bit!) redistributable package](https://aka.ms/vs/17/release/vc_redist.x86.exe)

***

# Installation

### Step by step guide to install the software
![fort_installation](https://github.com/tnodir/fort/assets/77551811/38924bb3-7baf-45db-a853-4fd970fcc77e)

### Details of what the various options during installation mean
- Windows Explorer integration
> Adds an entry to the Windows Explorer right-click menu, making it easier to control applications
- Windows Service
> Installs Fort Firewall as a service for increased security and stability
- Portable
> Makes Fort Firewall portable, so that all settings and changes are saved in the installer folder, making it easier to transfer settings to another system. Please don't remove the README.portable file. This will reverse the portability of the application.

***

# Basic Configuration

### How Fort Firewall works by default
Fort Firewall has 5 filter modes:
<br><br>![image](https://github.com/tnodir/fort/assets/77551811/d31c549a-95e9-4cbe-bb43-71685965df4a)

- Auto-Learn
> All apps are allowed, except the blocked apps. Disabled App Groups are blocked.
- Ask To Connect
> !Not yet implemented!
- Block, if not allowed
> All apps are blocked, except the allowed apps. Disabled App Groups are blocked.
- Allow, if not blocked
> All apps are allowed, except the blocked apps. Disabled App Groups are allowed.
- Ignore, if not blocked or allowed
> Any new apps will be ignored and will not appear in the 'Programs' window.

<br>

Filter Mode                       | New App | Disabled Group | Enabled Group
-----------------------------------|---------|----------------|--------------
 Auto-Learn                        | Allow   | Block          | App Group Action*
 Block, if not allowed             | Block   | Block          | App Group Action*
 Allow, if not blocked             | Allow   | Allow          | App Group Action*
 Ignore, if not blocked or allowed | Ignore  | Ignore         | App Group Action*

*This means that everything depends on the user rules in the Application Groups.

<br>

**By default, the Fort Firewall operates in 'Auto-Learn' mode.**
<br>So if you want better security, the best practice is to use 'Block, if not allowed' and manually allow any new applications that you trust.

~~### Explanation of common firewall features and their usage~~
~~### Discuss the need for frequent updates and where/how to set that up~~

***

~~# Advanced Features~~

~~### Deep dive into more complex features of the firewall software~~
~~### How and when to use these features (VPN integration, Intrusion Detection System, etc.)~~

***

~~# Testing the Firewall~~
~~### Methods for ensuring the firewall is set up correctly and is actively protecting your system~~
~~### Discussing common troubleshooting steps~~

***

~~# Maintenance and Support~~
~~### Details about regular updates~~
~~### Contact information for support if issues arise~~
~~### Where to look for FAQs or common issues~~

***

~~# Appendices~~
~~### Glossary of terms~~