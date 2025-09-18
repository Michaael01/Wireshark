# ICMP Protocol Analysis

## Introduction to ICMP in Wireshark

The Internet Control Message Protocol (ICMP) is a core protocol in the Internet Protocol (IP) suite. It is mainly used to test the reachability of devices across a network, whether on a Local Area Network (LAN), Wide Area Network (WAN), or the wider Internet. ICMP enables communication between devices by reporting errors and providing diagnostic information.

One of the most common tools that uses ICMP is the ping command, which checks if a device is reachable by sending echo request and reply messages. ICMP operates at Layer 3 (Network Layer) of the OSI model. At this layer, devices are identified by their IP addresses, and ICMP helps determine whether communication at the IP level is successful.

In practice, ICMP is widely used for network diagnostics, troubleshooting, and error reporting. By capturing ICMP traffic in Wireshark, network engineers can analyze connectivity issues, detect unreachable devices, and gain insights into network behavior.

## Purpose of ICMP

1. Control and Diagnostics

- ICMP is not used for transmitting data but for control and diagnostic functions.
- It helps ensure that connectivity across networks is working properly by carrying control packets instead of user data packets.

2. Error Reporting and Notifications

- ICMP sends error messages and operational information related to IP processing.
- For example, it can notify the source when the destination is unreachable, when a packet’s lifetime (TTL) has expired, or when there is a routing problem.

3. Network Management and Path Discovery

- ICMP is essential for maintaining a healthy and manageable network.
- Tools like ping and traceroute use ICMP to test reachability and reveal the path packets take across networks, including the number of hops or service providers involved.

## Structure of an ICMP Packet

An ICMP message is carried inside an IP packet since ICMP works at Layer 3 (Network Layer) of the OSI model.

1. IP Header (comes first, as ICMP is encapsulated in IP)

- Source IP Address – where the packet originates.
- Destination IP Address – the intended target device.
- TTL (Time To Live) – maximum hops before packet is discarded.
- Protocol – indicates the upper-layer protocol (for ICMP, the value is 1).
- Header Checksum – error-checking for the IP header.
- Flags, Identifier, Fragment Offset – used for fragmentation/reassembly.

2. ICMP Header

- Type – defines the ICMP message (e.g., Echo Request = 8, Echo Reply = 0, Destination Unreachable = 3).
- Code – provides further detail about the message type (e.g., for Destination Unreachable, code can indicate whether it’s due to network, host, port, etc.).
- Checksum – error detection for the ICMP header and data.
- Rest of Header / Data – depends on the ICMP type. For Echo messages, it often includes:
- Identifier – helps match requests and replies.
- Sequence Number – helps track multiple echo requests.
- Timestamp / Payload Data – may contain data such as round-trip timing.

<img width="894" height="367" alt="image" src="https://github.com/user-attachments/assets/59158cdb-c44a-4b1f-b1c0-d0bf467cd385" />

## ICMP Code

This is important to know in wireshark when analyzing different packet. This will give clear visibility of what is happening at the packet level.

<img width="607" height="669" alt="image" src="https://github.com/user-attachments/assets/ce6422a8-ae22-48bc-af6d-7559d02559d4" />

## ICMP Use Cases


1. Ping (Echo Request/Reply)

- Example: ping 8.8.8.8 (Google DNS).
- Used to check whether a host is reachable.
- Provides Round Trip Time (RTT) to measure network latency.

2. Traceroute

- Helps understand the connectivity between two hosts.
- Reveals the path packets take and the number of intermediate routers (hops).
- Useful for identifying where delays or failures occur in the route.

3. Error Reporting

- ICMP sends notifications when issues occur at the network level.

- Examples: Destination Unreachable (host or network down), Time Exceeded (TTL expired), Redirect messages (better route available).

4. Network Performance Monitoring

- Used to measure performance indicators like latency, packet loss, and jitter.

- Example: Performing a speed/latency test (e.g., pinging from Oklahoma to a server).

- If RTT is abnormally high, it signals possible congestion or routing problems.

5. Network Topology Discovery

- Tools based on ICMP (like traceroute or advanced network mappers) can discover the structure of a network.

- Identifies routers, hops, and service providers in the communication path.

- Useful for network mapping and troubleshooting.

## ICMP Analysis in Wireshark

When analyzing ICMP traffic in Wireshark, filters can be applied to capture specific message types:

1. ICMP Echo Request (Ping Request)

- Filter: icmp.type == 8

This shows packets where one device is checking if another device is reachable.

2. ICMP Echo Reply (Ping Response)

- Filter: icmp.type == 0

This shows packets where the target device responds, confirming it is reachable.

By comparing request and reply pairs, you can measure:

- Round Trip Time (RTT) – the time between request and reply.

- Packet loss – if requests have no replies.

- Path or hop behavior – when combined with traceroute.

<img width="1531" height="680" alt="image" src="https://github.com/user-attachments/assets/03079827-928e-4890-b78c-4282f3f8808e" />

## Conclusion

- ICMP is a key protocol for testing connectivity and troubleshooting networks.

- Wireshark makes it easy to analyze ICMP packets and visualize their flow.

- Understanding ICMP helps identify errors, performance issues, and suspicious scanning activities.
