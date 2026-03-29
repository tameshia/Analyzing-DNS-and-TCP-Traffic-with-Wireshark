# Analyzing DNS and TCP Traffic with Wireshark

## Objective
Use Wireshark to capture and analyze basic network traffic, with a focus on DNS queries and TCP communication, in order to better understand how devices communicate across a network.

## Tools Used
- Wireshark

## Environment Used
- Windows 11 Pro

## Lab Description
This lab focuses on using Wireshark to capture and analyze network traffic. Packet analysis is an important foundational skill in cybersecurity because it helps reveal how systems communicate, what protocols are in use, and how requests and responses move across a network.

In this exercise, I used Wireshark to capture live traffic and examine DNS and TCP activity. I reviewed how DNS queries are used to resolve domain names and how TCP traffic supports connection-based communication between systems.

## Skills Demonstrated
- Capturing live network traffic in Wireshark
- Applying protocol filters to isolate traffic
- Identifying DNS queries and responses
- Reviewing basic TCP communication
- Interpreting packet details in a structured way
- Documenting technical observations clearly

## About DNS and TCP
**DNS (Domain Name System)** is used to translate domain names into IP addresses so systems can locate each other on a network.

**TCP (Transmission Control Protocol)** is a connection-oriented protocol used to deliver data reliably between devices. It supports communication by using features such as sequencing, acknowledgments, and retransmission.

Reviewing DNS and TCP traffic helps build a stronger understanding of how common network communication works and how that traffic appears in packet captures.

## Procedure

---

Open **Wireshark** and select the network interface you want to capture traffic from.

![Wireshark interface selection](screenshots/wireshark-interface-selection.png)

---

Start the packet capture on the active network interface.

![Wireshark live capture](screenshots/wireshark-live-capture.png)

---

To generate DNS traffic, open a web browser and visit a website or use a command such as `nslookup` to query a domain.

![Generated DNS traffic](screenshots/generated-dns-traffic.png)

---

In Wireshark, use the display filter:

```text
dns
