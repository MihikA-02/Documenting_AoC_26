# Day 15: Who Turned Out the Lights?

**Cybersecurity concepts learned:** Network traffic analysis, Packet capture, TCP/IP, HTTP, DNS

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** Network traffic analysis: a training capture, then a capture of the attack on the power controls.

## 2. Learning Objectives
Filter packets, follow conversations and reconstruct attacker actions.

## 3. Concepts and Technical Definitions
**Packet capture (PCAP).** A saved record of network traffic.

**IP address.** Identifies a network interface for delivery.

**TCP.** Connection-based transport that orders and retransmits data.

**DNS.** Resolves names to addresses.

**HTTP.** Web request and response protocol, readable on the wire without TLS.

**Basic authentication.** Sends username and password Base64 encoded, not encrypted.

**IDOR.** Access to records by changing an identifier without an ownership check.

## 4. Tools and Technologies
**Wireshark** is a graphical protocol analyser. It decodes packets, applies display filters, reassembles streams, searches packet contents and lists some credentials.

## 5. Commands and Syntax
| Filter or action | Result |
|---|---|
| `http.request` | Shows HTTP requests only |
| `dns` | Shows DNS traffic |
| `ip.addr == 10.0.0.5` | Traffic to or from that address |
| Edit, Find Packet | Search for a string |
| Follow, HTTP Stream | Full request and reply |
| Tools, Credentials | Detected logins |

The address is an example.

## 6. Practical Methodology
1. Practise filters on the training capture.
2. Inspect HTTP requests and the User-Agent.
3. Search for words linked to the outage.
4. Review credentials.
5. Compare the check-in requests and responses for differences.

## 7. Important Technical Points
**Extra context** (may go beyond the room).

Display filters hide packets without deleting them; capture filters limit what is recorded. An unusual response size is a clue to inspect, not proof. Capture only traffic you are authorised to see.

## 8. Findings and Observations
**Room content.** Plain HTTP exposed credentials and the request used against the controls. Sequential identifier requests showed IDOR abuse.

**My experience.** I applied filters repeatedly and opened almost every relevant packet to find details such as credentials and archive files.

## 9. Challenges and Troubleshooting
**My experience.** The volume of traffic made finding evidence time-consuming.

**Extra context (common fixes).** Red filter bar: fix the syntax. No HTTP visible: the traffic may be encrypted or on another protocol.

## 10. Key Takeaways
**My takeaway.** Filtering, inspecting and correlating packets turns raw traffic into evidence.

## 11. Important Keywords
- **Protocol:** agreed rules for communication.
- **Stream:** one conversation's ordered data.
- **User-Agent:** client's self-description.

## 12. Further Learning
TShark, TLS handshakes, Zeek and intrusion detection.
