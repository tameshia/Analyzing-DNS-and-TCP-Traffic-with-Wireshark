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
```

Then press **Enter** or click the blue arrow to apply the filter. This displays DNS traffic and helps isolate DNS queries and responses from other packets in the capture.

![DNS filter results](screenshots/dns-filter-results.png)

---

Select a DNS packet and review the packet details in the middle pane. Focus on items such as:
- query name
- query type
- source IP address
- destination IP address
- response data if present

The packet details pane helps break down the contents of each packet so you can better understand what information is being sent and received.

![DNS packet details](screenshots/dns-packet-details.png)

---

To review TCP traffic, use the display filter:

```text
tcp
```

Then press **Enter** or click the blue arrow to apply the filter. This displays TCP packets and helps isolate connection-based communication.

![TCP filter results](screenshots/tcp-filter-results.png)

---

Select a TCP packet and review details such as:
- source IP address
- destination IP address
- source port
- destination port
- sequence number
- acknowledgment number
- TCP flags

These fields help show how the communication is structured and can provide insight into how a connection is established and maintained.

![TCP packet details](screenshots/tcp-packet-details.png)

---

After reviewing the packet capture, stop the capture by clicking the red **Stop** button in the toolbar. This ends the live capture and allows you to review the collected packets more easily.

---

Review the traffic for patterns in communication. For example, DNS packets may appear before a web connection is established, and TCP packets may show connection setup and ongoing communication between devices.

## Key Packet Fields to Review
When reviewing packets in Wireshark, I focused on the following fields:

### DNS
- **Source** – the sender of the packet
- **Destination** – the receiver of the packet
- **Protocol** – identifies the traffic as DNS
- **Query Name** – the domain name being requested
- **Query Type** – the type of DNS record requested
- **Response Data** – the resolved IP address or returned answer

### TCP
- **Source Port** – the sender’s port number
- **Destination Port** – the receiver’s port number
- **Sequence Number** – helps track the order of transmitted data
- **Acknowledgment Number** – confirms received data
- **Flags** – indicates packet purpose, such as SYN, ACK, or FIN
- **Length** – shows the size of the packet payload

## Analysis Notes
When reviewing DNS traffic, I looked for:
- domain names being queried
- successful responses
- the relationship between DNS requests and later network communication

When reviewing TCP traffic, I looked for:
- source and destination ports
- evidence of connection establishment
- packet flow between systems
- general communication patterns between client and server

Reviewing both DNS and TCP traffic together helps show how systems first resolve a name and then begin communication with the destination.

## Example Investigation Questions
While reviewing the packet capture, I asked the following questions:
- What domain names are being queried?
- Did the DNS server return a successful response?
- Which IP address was returned for the requested domain?
- What ports are being used in the TCP communication?
- Can I identify the beginning of a TCP connection?
- Does the packet flow match expected client-server behavior?

## Key Takeaways
- Wireshark can be used to capture and analyze live network traffic.
- DNS traffic shows how domain names are resolved into IP addresses.
- TCP traffic shows connection-based communication between systems.
- Display filters help isolate specific protocols for analysis.
- Reviewing packet details helps build foundational network security and troubleshooting skills.

## Why This Matters
Knowing how to capture and analyze network traffic is a useful foundational skill in IT and cybersecurity. Help desk staff, system administrators, and security analysts use packet analysis to troubleshoot connectivity issues, verify communication patterns, and better understand how systems interact across a network.

---

## Navigation

[⬅ Back to Main README](https://github.com/tameshia/Cybersecurity-Labs) | [⬅ Previous Lab](https://github.com/tameshia/Configuring-Windows-Defender-Firewall-Rules) | [⏭ Next Lab →](https://github.com/tameshia/Exploring-Web-Application-Security-with-OWASP-Juice-Shop)
