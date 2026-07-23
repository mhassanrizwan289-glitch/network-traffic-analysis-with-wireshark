# Methodology

This project was completed by capturing live network traffic and analyzing different network protocols using Wireshark. Each lab focused on understanding a specific protocol and observing how it works during real communication.

---

# Lab 1 – Wireshark Installation and Packet Capture

## Objective

Install Wireshark and capture the first live network packets.

## Procedure

1. Installed Wireshark.
2. Installed Npcap.
3. Selected the active Wi-Fi interface.
4. Started packet capture.
5. Generated network traffic by opening websites.
6. Observed different packets.
7. Became familiar with the Wireshark interface.

---

# Lab 2 – DNS Analysis

## Objective

Understand how DNS converts a domain name into an IP address.

## Procedure

1. Started packet capture.
2. Opened a website.
3. Applied the DNS display filter.
4. Located DNS Query packets.
5. Located DNS Response packets.
6. Compared Transaction IDs.
7. Examined DNS Flags.
8. Reviewed Questions and Answer Records.

---

# Lab 3 – TCP Three-Way Handshake

## Objective

Understand how a reliable TCP connection is established.

## Procedure

1. Started packet capture.
2. Opened GitHub.
3. Applied TCP filters.
4. Identified SYN packets.
5. Identified SYN-ACK packets.
6. Identified ACK packets.
7. Compared source and destination ports.
8. Verified successful connection establishment.

---

# Lab 4 – HTTP Analysis

## Objective

Understand how HTTP communication works.

## Procedure

1. Started packet capture.
2. Opened an HTTP website.
3. Applied HTTP filters.
4. Identified HTTP GET requests.
5. Identified HTTP response packets.
6. Observed the HTTP status code.
7. Compared requests and responses.

---

# Lab 5 – HTTPS/TLS Analysis

## Objective

Understand how HTTPS protects communication using TLS.

## Procedure

1. Started packet capture.
2. Opened an HTTPS website.
3. Applied TLS filters.
4. Identified Client Hello.
5. Identified Server Hello.
6. Examined the server certificate.
7. Observed encrypted application data.
8. Understood the TLS Handshake process.

---

# Lab 6 – ICMP and ARP Analysis

## Objective

Understand connectivity testing and address resolution.

## Procedure

1. Started packet capture.
2. Generated ICMP traffic using the ping command.
3. Captured Echo Request packets.
4. Captured Echo Reply packets.
5. Generated ARP traffic.
6. Applied the ARP display filter.
7. Identified ARP Request packets.
8. Identified ARP Reply packets.
9. Compared IP addresses with MAC addresses.
