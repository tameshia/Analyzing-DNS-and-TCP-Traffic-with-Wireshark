# Analyzing DNS and TCP Traffic with Wireshark

## Objective
Use Wireshark to capture and analyze basic network traffic, with a focus on DNS queries and TCP communication, in order to better understand how devices communicate across a network.

## Tools Used
- Wireshark

## Environment Used
- Windows 11 Pro

## Lab Description
This lab focuses on using Wireshark to capture and analyze network traffic. Packet analysis is an important foundational skill in cybersecurity because it helps reveal how systems communicate, what protocols are in use, and how requests and responses move across a network.

In this exercise, I used Wireshark to capture live traffic on my Wi-Fi network interface and examine DNS and TCP activity. I reviewed how DNS queries are used to resolve domain names and how TCP traffic supports connection-based communication between systems.

## Skills Demonstrated
- Capturing live network traffic in Wireshark
- Identifying an active network interface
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

Open **Wireshark**. On the main screen, review the available network interfaces and identify the interface currently handling active traffic.

For this lab, I selected the **Wi-Fi** network interface because it was the active connection being used on my system.

![Wireshark interface selection](screenshots/wireshark-interface-selection.png)

---

To begin capturing traffic, double-click the **Wi-Fi** interface. Wireshark immediately starts a live packet capture on the selected interface.

As packets begin appearing in the top pane, Wireshark displays traffic in real time, including source and destination information, protocols, and packet length.

![Wireshark live capture](screenshots/wireshark-live-capture.png)

---

To generate DNS traffic for analysis, open a web browser and visit a website, or use a command such as `nslookup` to query a domain name. This creates network activity that Wireshark can capture and display.

For this lab, I generated traffic after starting the capture so I could review both DNS and TCP packets in the results.

![Generated DNS traffic](screenshots/generated-dns-traffic.png)

---

In Wireshark, use the display filter:

```text
dns
