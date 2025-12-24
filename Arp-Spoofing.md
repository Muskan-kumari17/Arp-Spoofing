# ARP Spoofing (ARP Poisoning)

## 📌 Introduction
ARP Spoofing, also known as ARP Poisoning, is a network-based attack technique where an attacker sends forged ARP (Address Resolution Protocol) messages within a local network. The attacker links their MAC address with the IP address of a legitimate device, such as a router or server.

This attack is commonly used to perform Man-in-the-Middle (MITM) attacks, allowing attackers to intercept, modify, or block network traffic.

---

## 🌐 What is ARP?
ARP (Address Resolution Protocol) is used to map IP addresses to MAC addresses in a local network. When a device wants to communicate with another device, it sends an ARP request to find the corresponding MAC address.

### ⚠️ Security Issue in ARP
ARP does not have authentication or verification mechanisms. Any device can reply to an ARP request, even if it is not the legitimate owner of the IP address. This makes ARP vulnerable to spoofing attacks.

---

## 🧠 How ARP Spoofing Works (Conceptual)
1. Attacker sends fake ARP replies to a victim.
2. Victim updates its ARP table with attacker’s MAC address.
3. Traffic meant for the legitimate device is redirected to the attacker.
4. Attacker can:
   - Sniff sensitive data
   - Modify packets
   - Drop packets (DoS)
   - Perform session hijacking

---

## 🔓 Possible Impacts
- Credential theft (usernames, passwords)
- Session hijacking
- Data manipulation
- Network disruption
- Privacy violation

---

## 🛡️ ARP Spoofing Detection
ARP spoofing can be detected by monitoring ARP traffic and identifying:
- Multiple MAC addresses mapped to the same IP
- Sudden changes in ARP tables
- Unusual ARP reply frequency

This repository focuses on **detecting ARP spoofing** rather than performing attacks.

---

## 🧪 Project Objective
The objective of this project is to:
- Understand how ARP spoofing occurs
- Learn why ARP is vulnerable
- Detect ARP spoofing using network packet analysis
- Build defensive cybersecurity skills (Blue Team perspective)

---

## 📂 Project Structure
