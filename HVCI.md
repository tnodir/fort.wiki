Fort Firewall uses custom driver, which creates an executable and writable memory area to run a payload code.

A "Core Isolation: Memory Integrity" feature of Windows 10+ prevents creating such memory area.

We tried to attestation sign the driver via new EV certificate by MS to fix the driver's limitation, but failed (see #108).

---
So for now users have to disable the "Core Isolation: Memory Integrity" feature:

1. Open the **Privacy & security >> Windows Security >> Device security** tab from "Settings", and click on "Core Isolation":

<img width="994" height="663" alt="2026-0121_161253_Windows_Security" src="https://github.com/user-attachments/assets/6d03ee34-e5d8-4ef5-9057-5b10d33d4115" />

2. Then turn off the "Memory Integrity":

<img width="1017" height="1255" alt="2026-0121_161343_Windows_Security" src="https://github.com/user-attachments/assets/3f159751-86ab-473c-ac00-ed8826d4c04a" />
