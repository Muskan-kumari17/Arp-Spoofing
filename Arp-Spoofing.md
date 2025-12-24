# ARP Spoofing (ARP Poisoning)

## 📌 Introduction
ARP Spoofing, also known as ARP Poisoning, is a network-based attack technique where an attacker sends forged ARP (Address Resolution Protocol) messages within a local network. The attacker links their MAC address with the IP address of a legitimate device, such as a router or server.

This attack is commonly used to perform Man-in-the-Middle (MITM) attacks, allowing attackers to intercept, modify, or block network traffic.

---

## 🌐 What is ARP?
ARP (Address Resolution Protocol) is used to map IP addresses to MAC addresses in a local network. When a device wants to communicate with another device, it sends an ARP request to find the corresponding MAC address.


<img width="300" height="168" alt="Image" src="https://github.com/user-attachments/assets/36c788cc-8bda-4fd8-af73-cab0ac33d2af" />

### ⚠️ Security Issue in ARP
ARP does not have authentication or verification mechanisms. Any device can reply to an ARP request, even if it is not the legitimate owner of the IP address. This makes ARP vulnerable to spoofing attacks.

---

## 🧠 How ARP Spoofing Works (Conceptual)
1. Attacker sends fake ARP replies to a victim.
   
   ![Image](https://github.com/user-attachments/assets/98e0723b-b5b1-4634-bf56-d7168f8bbe9f)

3. Victim updates its ARP table with attacker’s MAC address.

 ![Image](https://github.com/user-attachments/assets/4390ccaf-4ed6-4b07-adbb-112e4a701761)

4. Traffic meant for the legitimate device is redirected to the attacker.
5. Attacker can:
   - Sniff sensitive data
   - Modify packets
   - Drop packets (DoS)
   - Perform session hijacking

![Image](https://github.com/user-attachments/assets/549af8b8-7366-4795-a02d-16fcc0465bbf)
---

## 🔓 Possible Impacts
- Credential theft (usernames, passwords)
- Session hijacking
- Data manipulation
- Network disruption
- Privacy violation

<img width="1024" height="942" alt="Image" src="https://github.com/user-attachments/assets/42dba655-bc3d-4c1c-9c40-10ec8f8e3e04" />
---

## 🛡️ ARP Spoofing Detection
ARP spoofing can be detected by monitoring ARP traffic and identifying:
- Multiple MAC addresses mapped to the same IP
- Sudden changes in ARP tables
- Unusual ARP reply frequency

This repository focuses on **detecting ARP spoofing** rather than performing attacks.

# Some Prevention tips:

![Image](https://github.com/user-attachments/assets/2165ad53-26fc-4997-83b8-1f28d8e59bb0)
---

## 🧪 Project Objective
The objective of this project is to:
- Understand how ARP spoofing occurs
- Learn why ARP is vulnerable
- Detect ARP spoofing using network packet analysis
- Build defensive cybersecurity skills (Blue Team perspective)

---
