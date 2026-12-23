# CCNA-Lab-IPv4-Subnetting-CIDR-Subnet-Masks-and-Subnet-Ranges
IPv4-Subnetting

# CCNA Lab: IPv4 Subnetting — CIDR, Subnet Masks, and Subnet Ranges

## Overview

This lab covers IPv4 subnetting fundamentals, including CIDR notation, subnet masks, host calculations, block sizes, and identifying network ranges.

The exercises cover both Class C and Class B IPv4 subnetting using Cisco CCNA concepts.

## Learning Objectives

- Understand IPv4 address classes.
- Differentiate static and dynamic IP addressing.
- Understand CIDR prefix notation.
- Convert CIDR prefixes into subnet masks.
- Calculate network and host bits.
- Determine total and usable host addresses.
- Calculate subnet block sizes.
- Identify network addresses and broadcast addresses.
- Calculate first and last usable IP addresses.

## 1. IPv4 Address Classes

| Class | First Octet Range | Purpose |
|---|---|---|
| A | 1–126 | Traditional large networks |
| B | 128–191 | Traditional medium networks |
| C | 192–223 | Traditional small networks |
| D | 224–239 | Multicast |
| E | 240–255 | Experimental/reserved |

Examples:

- `10.20.30.40` — Class A
- `172.20.5.1` — Class B
- `192.168.10.10` — Class C
- `230.1.1.1` — Class D

## 2. Static and Dynamic IP Addressing

**Static IP Addressing**

An IP address is manually configured on a device. Commonly used for servers, routers, and network infrastructure.

**Dynamic IP Addressing**

A DHCP server automatically assigns network settings to devices.

DHCP can provide:
- IP address
- Subnet mask
- Default gateway
- DNS server

## 3. CIDR Notation

IPv4 addresses contain 32 bits divided into four octets.

CIDR notation identifies how many bits belong to the network portion.

| CIDR | Subnet Mask | Host Bits |
|---|---|---:|
| /8 | 255.0.0.0 | 24 |
| /16 | 255.255.0.0 | 16 |
| /24 | 255.255.255.0 | 8 |
| /25 | 255.255.255.128 | 7 |
| /26 | 255.255.255.192 | 6 |
| /27 | 255.255.255.224 | 5 |
| /28 | 255.255.255.240 | 4 |
| /30 | 255.255.255.252 | 2 |

## 4. Host Calculation

Formulas:

- Host bits = 32 − prefix length
- Total addresses = 2^(host bits)
- Usable hosts = 2^(host bits) − 2

Examples:

| CIDR | Host Bits | Total Addresses | Usable Hosts |
|---|---:|---:|---:|
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /20 | 12 | 4,096 | 4,094 |
| /18 | 14 | 16,384 | 16,382 |
| /19 | 13 | 8,192 | 8,190 |

Note: `/31` point-to-point networks and `/32` host routes have special uses.

## 5. Block Size Method

The block size is calculated using:

**Block Size = 256 − Interesting Subnet Mask Octet**

For example, `/26`:

- Subnet mask: `255.255.255.192`
- Block size: `256 − 192 = 64`

The subnet ranges in the fourth octet are:

| Network | Address Range | Broadcast |
|---|---|---|
| 192.168.1.0/26 | .0–.63 | 192.168.1.63 |
| 192.168.1.64/26 | .64–.127 | 192.168.1.127 |
| 192.168.1.128/26 | .128–.191 | 192.168.1.191 |
| 192.168.1.192/26 | .192–.255 | 192.168.1.255 |

## 6. Class C Subnetting Practice

### Example 1: 192.168.1.100/26

- Subnet mask: `255.255.255.192`
- Block size: 64
- Network address: `192.168.1.64`
- Broadcast address: `192.168.1.127`
- First usable IP: `192.168.1.65`
- Last usable IP: `192.168.1.126`
- Usable hosts: 62

### Example 2: 192.168.1.180/26

- Network address: `192.168.1.128`
- Broadcast address: `192.168.1.191`
- First usable IP: `192.168.1.129`
- Last usable IP: `192.168.1.190`
- Usable hosts: 62

### Example 3: 192.168.1.230/26

- Network address: `192.168.1.192`
- Broadcast address: `192.168.1.255`
- First usable IP: `192.168.1.193`
- Last usable IP: `192.168.1.254`
- Usable hosts: 62

## 7. Class B Subnetting Practice

### Example 1: 172.16.35.10/20

- Subnet mask: `255.255.240.0`
- Block size: 16
- Network address: `172.16.32.0`
- Broadcast address: `172.16.47.255`
- Usable hosts: 4,094

### Example 2: 172.16.70.25/20

- Network address: `172.16.64.0`
- Broadcast address: `172.16.79.255`
- First usable IP: `172.16.64.1`
- Last usable IP: `172.16.79.254`
- Usable hosts: 4,094

### Example 3: 172.16.130.50/18

- Subnet mask: `255.255.192.0`
- Block size: 64
- Network address: `172.16.128.0`
- Broadcast address: `172.16.191.255`
- First usable IP: `172.16.128.1`
- Last usable IP: `172.16.191.254`
- Usable hosts: 16,382

### Example 4: 172.20.100.25/20

- Network address: `172.20.96.0`
- Broadcast address: `172.20.111.255`
- First usable IP: `172.20.96.1`
- Last usable IP: `172.20.111.254`
- Usable hosts: 4,094

### Example 5: 172.20.150.75/18

- Network address: `172.20.128.0`
- Broadcast address: `172.20.191.255`
- First usable IP: `172.20.128.1`
- Last usable IP: `172.20.191.254`
- Usable hosts: 16,382

### Example 6: 172.20.200.100/19

- Subnet mask: `255.255.224.0`
- Block size: 32
- Network address: `172.20.192.0`
- Broadcast address: `172.20.223.255`
- First usable IP: `172.20.192.1`
- Last usable IP: `172.20.223.254`
- Usable hosts: 8,190

## 8. Verification and Key Takeaways

The following methods were practiced throughout the exercises:

1. Identify the CIDR prefix.
2. Determine the subnet mask.
3. Find the interesting octet.
4. Calculate the block size.
5. Identify the subnet range containing the given IP.
6. Determine the network and broadcast addresses.
7. Calculate the usable IP range.
8. Calculate the number of usable hosts.

**Key takeaway:** The block-size method makes it easier to identify subnet boundaries without converting every IPv4 address into binary.

## 9. Completion

Completed the IPv4 subnetting lessons covering CIDR, subnet masks, host calculations, and Class C and Class B subnetting exercises.

- Day 13: Subnetting Part 1
- Day 14: Subnetting Part 2
- Final review quiz: 8/8

**Status: Completed**
