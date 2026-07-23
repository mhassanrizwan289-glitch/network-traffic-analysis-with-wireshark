# Findings

This project helped me understand how different network protocols work together during communication. By capturing live traffic, it became easier to relate networking concepts with real packet data.

---

# Lab 1 – Packet Capture

## Observations

- Successfully installed Wireshark and Npcap.
- Captured live network traffic.
- Observed different types of packets.
- Learned the purpose of the Source, Destination, Protocol, Length, and Info columns.

---

# Lab 2 – DNS Analysis

## Observations

- Identified DNS Query packets.
- Identified DNS Response packets.
- Verified matching Transaction IDs.
- Observed successful DNS responses.
- Understood how domain names are translated into IP addresses.

## Security Perspective

- DNS is the first step before connecting to most websites.
- Suspicious DNS requests may indicate malicious activity.
- Unknown domains should always be investigated.

---

# Lab 3 – TCP Three-Way Handshake

## Observations

- Identified SYN packets.
- Identified SYN-ACK packets.
- Identified ACK packets.
- Verified a successful TCP connection.
- Observed the use of temporary client ports.
- Observed communication over port 443.

## Security Perspective

- TCP establishes a reliable connection before transferring data.
- Missing handshake packets may indicate firewall rules or connectivity issues.

---

# Lab 4 – HTTP Analysis

## Observations

- Captured HTTP GET requests.
- Captured HTTP response packets.
- Observed the HTTP 200 OK status code.
- Compared client requests with server responses.

## Security Perspective

- HTTP traffic is not encrypted.
- Sensitive information transmitted over HTTP can be intercepted.
- HTTPS should always be preferred for secure communication.

---

# Lab 5 – HTTPS/TLS Analysis

## Observations

- Identified the Client Hello packet.
- Identified the Server Hello packet.
- Examined the server certificate.
- Observed encrypted application data.
- Understood the TLS Handshake process.

## Security Perspective

- HTTPS encrypts transmitted data.
- TLS certificates help verify the server's identity.
- Encryption protects sensitive information from interception.

---

# Lab 6 – ICMP and ARP Analysis

## Observations

- Captured ICMP Echo Request packets.
- Captured ICMP Echo Reply packets.
- Observed successful connectivity using Ping.
- Captured ARP Request packets.
- Captured ARP Reply packets.
- Observed how IP addresses are mapped to MAC addresses.

## Security Perspective

- ICMP is useful for troubleshooting network connectivity.
- ARP enables communication within local networks.
- ARP spoofing attacks can redirect network traffic if security controls are not in place.
