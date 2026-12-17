# CYBER-SECURITY

Network firewall (iptables) and intrusion detection (Snort) exercises — part of the CYBERLID project.

![Static Badge](https://img.shields.io/badge/security-network-blue)

## Overview

Practical network security exercises covering iptables firewall configuration and Snort intrusion detection system (IDS) setup. Includes rule examples for traffic filtering, logging, and real-time network monitoring.

## Key Features

- iptables firewall rules (default DROP policies, service whitelisting, ICMP handling)
- Packet logging with LOG target and dmesg verification
- Snort IDS configuration in listen mode with community ruleset
- Attack simulation guidance (Nmap scans, ARP spoofing detection)

## Tech Stack

- iptables (netfilter)
- Snort IDS
- Shell/Bash

## Project Structure

```
CYBER-SECURITY/
└── README.md   # iptables and Snort exercise guide
```

## Usage

Follow the exercise steps in README.md to configure iptables rules and run Snort in IDS listen mode. Replace `interface` with your actual network interface name.

## Security / Disclaimer

Part of the CYBERLID project. For authorized security testing and defensive network administration only. Do not use against networks or systems you do not own or have explicit written permission to test.
