# Project 4: Wireshark Attack PCAP Analysis

**Author:** Reinaldo Hermelo  
**Completed:** November 30, 2026  
**Full write-up:** [Project4_Wireshark_Attack_PCAP_Analysis_Report.docx](Project4_Wireshark_Attack_PCAP_Analysis_Report.docx)

## Overview
I analyzed two provided packet captures that contain simulated attacks: a TCP SYN port scan and an HTTP brute-force pattern. The goal was to find the attacker, describe the behavior, and support the conclusion with packet evidence.

## Tools
Wireshark, display filters, Follow TCP Stream.

## Analysis

### Port scan capture
**1. Open the PCAP.** The capture contains 10 TCP packets.

![Port scan PCAP opened](images/01-port-scan-pcap.png)

**2. Filter TCP traffic and identify the attacker.** Filtering on `ip.src == 192.168.56.10` shows every packet coming from one host.

![TCP traffic filtered](images/02-tcp-filtered.png)
![Attacker IP identified](images/03-attacker-ip.png)

**3. Follow the TCP stream.** Stream 0 shows only the initial SYN, with no completed handshake.

![Follow TCP stream](images/04-follow-tcp-stream.png)

### HTTP brute-force capture (optional)
![HTTP brute-force traffic](images/05-http-bruteforce.png)

## Attack Summary
This is a **TCP SYN port scan**. The attacker, `192.168.56.10`, targeted `192.168.56.20`.

- 10 TCP packets, all from source port 44444 to sequential destination ports 20 to 29, including FTP (21), SSH (22), Telnet (23), and SMTP (25).
- Every packet has only the SYN flag set, carries no data (`Len=0`), and shows the same timestamp (0.000000), which suggests an automated tool.
- No SYN-ACK or RST replies appear, so the capture does not show which ports were open.
- The pattern is consistent with reconnaissance to find available services.

In the second PCAP, `192.168.56.30` sent 15 packets to port 80 on the same target, one per second, from incrementing source ports (50000 to 50014). This repetition is consistent with an automated HTTP brute-force attempt. The packets have no payload, so login attempts or credentials cannot be confirmed.

## Reflection

**Why are patterns more important than individual packets?** A single SYN packet is normal. Ten SYN packets from one host to sequential ports on one target reveal a scan. Patterns show behavior and intent.

**How does PCAP analysis help incident response?** It shows who communicated with whom, when, and over which ports. That helps responders identify the attack, determine its scope, and decide on containment, such as blocking the source IP.

**How did this connect to earlier labs?** It reused display filters, TCP flag inspection, and stream following from the earlier Wireshark work, and applied them to threat hunting.

## Skills Demonstrated
PCAP analysis, TCP flag interpretation, attacker identification, port scan and brute-force recognition, evidence-based reporting.

## Safety Note
The captures are course-provided simulated traffic on private lab addresses.
