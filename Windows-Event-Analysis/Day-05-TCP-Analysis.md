# Day 5 – TCP Traffic Analysis

## Objective
Analyze TCP traffic and understand connection establishment and reset packets.

## Tool Used
- Wireshark 4.6.10
- Windows 11

## Display Filters
- tcp.flags.syn == 1 && tcp.flags.ack == 0
- tcp.flags.syn == 1 && tcp.flags.ack == 1
- tcp.flags.reset == 1

## Observed Findings
- Total packets captured: 340
- TCP SYN packets: 8
- TCP SYN-ACK packets: 8
- TCP RST packets: 3

## Packet Investigation
One examined RST packet contained:
- Source port: 443
- Destination port: 59503
- TCP flags: RST, ACK

## Analysis
- SYN initiates a TCP connection.
- SYN-ACK responds to a connection request.
- RST resets or terminates a TCP connection.
- Port 443 is commonly used for HTTPS.

Three RST packets were observed. TCP resets can occur during normal network activity and do not automatically indicate an attack.

Further packet-level investigation is required to determine the reason for each reset.

## Conclusion
Successfully captured and examined TCP traffic using Wireshark. Identified SYN, SYN-ACK and RST packets and understood their basic functions.
