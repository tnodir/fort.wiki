Fort Firewall is a user-friendly yet advanced security tool for Windows 7 and above.
It offers easy-to-use protection for beginners and customizable options for experienced users.

***

### Own kernel

Fort Firewall employs its own kernel driver, which is based on the Windows Filtering Platform (WFP). WFP is a set of system services and APIs provided by Microsoft that allows developers to create network filtering applications for Windows.

By using its own kernel driver based on WFP, Fort Firewall can efficiently and securely filter network traffic, ensuring high performance and reliability. This approach provides a solid foundation for Fort Firewall's advanced features and enables seamless integration with the Windows operating system.

***

### Windows Explorer integration

It offers seamless Windows Explorer integration, making it even easier for users to manage and block applications. With this integration, users can simply right-click on a file in Windows Explorer and access Fort Firewall's options directly from the context menu.

This allows users to quickly set up custom rules, block or unblock applications, and adjust settings without needing to open the main Fort Firewall interface.

![Picture1](https://user-images.githubusercontent.com/77551811/237048597-d1cf6ee7-b284-4a1d-972e-6fa1693cb860.png)

***

### Application groups

By monitoring inbound and outbound network traffic, Fort Firewall effectively filters IP addresses and application groups. It allows you to create rules to block or permit specific IP addresses and control app groups' access to the internet.

Additionally, it supports wildcards in program path names, enabling flexible rule creation for various applications. This ensures a secure and customized browsing experience, tailored to your needs.

![Picture2](https://user-images.githubusercontent.com/77551811/237048735-f38854c3-ead5-43f3-98ac-760a7f4efcb1.png)

***

### Speed limits

As well as filtering IP addresses and controlling application groups' access to the web, Fort Firewall also allows you to apply speed limits to application groups.

By setting custom bandwidth limits, you can manage and prioritize network usage for different applications, ensuring optimal performance and preventing network congestion.

![Picture4](https://user-images.githubusercontent.com/77551811/237048881-94d91481-f5fe-4365-afa7-18f43cb68df8.png)

***

### Zones

Fort Firewall offers a unique feature called "Zones" that allows you to block IP addresses more efficiently. Zones are user-defined groups of IP addresses or IP ranges with a shared set of rules.

By organizing IP addresses into Zones, you can easily create and manage specific rules for blocking or allowing access to these groups. This simplifies the process of filtering out unwanted traffic and enhances the security of your browsing experience.

![Picture5](https://user-images.githubusercontent.com/77551811/237048977-368aedf9-94dc-48bd-bb5f-d9a70094e310.png)

***

### Traffic Statistics

At the user's request, Fort Firewall has a built-in function to store traffic statistics. This functionality enables users to keep track of their network activity, providing valuable insights into data usage, connection patterns, and potential security threats.

![Picture6](https://user-images.githubusercontent.com/77551811/237049034-a3d39191-d78f-4903-9a51-14db5f9ed6e2.png)

***

### Traffic Graph

Fort Firewall includes a simple graphical display of bandwidth usage, making it easy for users to visualize and understand their network activity. This visual representation showcases real-time data transfer rates, highlighting both incoming and outgoing traffic.

With this intuitive feature, users can easily monitor their bandwidth usage, identify potential bottlenecks or congestions, and make informed decisions about managing their network connections for optimal performance.

![Picture7](https://user-images.githubusercontent.com/77551811/237049079-cabf17c7-852c-4e61-bbd4-330591646cc9.png)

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

Fort Firewall offers a portable installation option, which provides the advantage of being able to use the software on any system without a full installation. This enhances flexibility, as you can carry it on a USB stick or other portable devices. Furthermore, it leaves no trace on the host system, enhancing privacy.

Please don't remove the `README.portable` file, as this will reverse the portability of the application!

The correct way to uninstall Fort Firewall is as follows:
- Open the 'My Fort' window and uninstall the driver from there.
- Delete the application folder.
