# CCNA Lab: IPv4 Subnetting — CIDR, Subnet Masks, and Subnet Ranges

## Overview

This lab covers IPv4 subnetting fundamentals, including CIDR notation, subnet masks, host calculations, block sizes, and identifying network ranges.

The exercises cover both Class C and Class B IPv4 subnetting using Cisco CCNA concepts.

## Learning Objectives

- Understand IPv4 address classes.
- Differentiate static and dynamic IP addressing.
- Understand CIDR prefix notation.
- Convert CIDR prefixes into subnet masks.
- Calculate network bits and host bits.
- Determine total and usable host addresses.
- Calculate subnet block sizes.
- Identify network and broadcast addresses.
- Calculate first and last usable IP addresses.
- Solve subnetting problems using the block-size method.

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

Note: `127.0.0.0/8` is reserved for loopback, and `0.0.0.0/8` has special uses.

## 2. Static and Dynamic IP Addressing

### Static IP Addressing

An IP address is manually configured on a device.

Commonly used for:
- Servers
- Routers
- Switch management interfaces
- Network infrastructure

### Dynamic IP Addressing

A DHCP server automatically assigns network settings to devices.

DHCP can provide:
- IP address
- Subnet mask
- Default gateway
- DNS server

## 3. CIDR Notation

IPv4 addresses contain 32 bits divided into four octets.

Each octet contains 8 bits.

CIDR notation identifies how many bits belong to the network portion.

| CIDR | Subnet Mask | Network Bits | Host Bits |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 8 | 24 |
| /16 | 255.255.0.0 | 16 | 16 |
| /24 | 255.255.255.0 | 24 | 8 |
| /25 | 255.255.255.128 | 25 | 7 |
| /26 | 255.255.255.192 | 26 | 6 |
| /27 | 255.255.255.224 | 27 | 5 |
| /28 | 255.255.255.240 | 28 | 4 |
| /30 | 255.255.255.252 | 30 | 2 |

### Important Formulas

**Host bits:**

`32 − CIDR prefix = Host bits`

**Total addresses:**

`2^(Host bits)`

**Usable hosts:**

`2^(Host bits) − 2`

The subtraction of two accounts for the network and broadcast addresses in ordinary IPv4 subnets.

## 4. Subnetting Solving Procedure

This is the step-by-step method used to solve IPv4 subnetting problems.

### Step 1: Identify the CIDR prefix

Example:

`192.168.1.100/26`

The prefix is `/26`.

This means:
- 26 network bits
- 6 host bits

### Step 2: Determine the subnet mask

Convert the CIDR prefix into its subnet mask.

For `/26`:

`255.255.255.192`

The last octet is the interesting octet because it is neither 0 nor 255.

### Step 3: Calculate the block size

Formula:

**Block Size = 256 − Interesting Subnet Mask Octet**

For `/26`:

`256 − 192 = 64`

The block size is 64.

### Step 4: Identify the subnet ranges

Start at zero and keep adding the block size.

For a block size of 64:

| Subnet | Last Octet Range |
|---|---|
| 1 | 0–63 |
| 2 | 64–127 |
| 3 | 128–191 |
| 4 | 192–255 |

### Step 5: Find the network address

Look at the given IP address and identify which subnet range contains it.

Example:

`192.168.1.100/26`

The last octet is 100.

100 belongs to the range 64–127.

Therefore:

Network address: `192.168.1.64`

### Step 6: Find the broadcast address

The broadcast address is the last address in the subnet range.

For the range 64–127:

Broadcast address: `192.168.1.127`

### Step 7: Find the usable IP range

- First usable IP = Network address + 1
- Last usable IP = Broadcast address − 1

Therefore:

- First usable: `192.168.1.65`
- Last usable: `192.168.1.126`

### Step 8: Calculate usable hosts

For `/26`:

- Host bits = 32 − 26 = 6
- Total addresses = 2⁶ = 64
- Usable hosts = 64 − 2 = 62

**Final Answer:**

| Result | Value |
|---|---|
| Network | `192.168.1.64` |
| Broadcast | `192.168.1.127` |
| First usable | `192.168.1.65` |
| Last usable | `192.168.1.126` |
| Usable hosts | **62** |

## 5. Subnet Mask and Block Size Reference

| CIDR | Subnet Mask | Interesting Octet | Block Size |
|---|---|---:|---:|
| /24 | 255.255.255.0 | — | 256 |
| /25 | 255.255.255.128 | 128 | 128 |
| /26 | 255.255.255.192 | 192 | 64 |
| /27 | 255.255.255.224 | 224 | 32 |
| /28 | 255.255.255.240 | 240 | 16 |
| /29 | 255.255.255.248 | 248 | 8 |
| /30 | 255.255.255.252 | 252 | 4 |
| /20 | 255.255.240.0 | 240 (third octet) | 16 |
| /18 | 255.255.192.0 | 192 (third octet) | 64 |
| /19 | 255.255.224.0 | 224 (third octet) | 32 |

When the interesting octet is the third octet, the subnet boundaries change in the third octet. The remaining fourth octet ranges from 0 to 255.

## 6. Class C Subnetting Practice

### Example 1: 192.168.1.100/26

**Given IP:** `192.168.1.100/26`

1. Subnet mask: `255.255.255.192`
2. Block size: `256 − 192 = 64`
3. Subnet ranges: 0–63, 64–127, 128–191, 192–255.
4. Given last octet: 100.
5. 100 belongs to 64–127.

**Answers:**

- Network address: `192.168.1.64`
- Broadcast address: `192.168.1.127`
- First usable IP: `192.168.1.65`
- Last usable IP: `192.168.1.126`
- Usable hosts: 62

### Example 2: 192.168.1.180/26

1. Block size: 64.
2. Third subnet range: 128–191.
3. 180 belongs to this range.

**Answers:**

- Network address: `192.168.1.128`
- Broadcast address: `192.168.1.191`
- First usable IP: `192.168.1.129`
- Last usable IP: `192.168.1.190`
- Usable hosts: 62

### Example 3: 192.168.1.230/26

1. Block size: 64.
2. Fourth subnet range: 192–255.
3. 230 belongs to this range.

**Answers:**

- Network address: `192.168.1.192`
- Broadcast address: `192.168.1.255`
- First usable IP: `192.168.1.193`
- Last usable IP: `192.168.1.254`
- Usable hosts: 62

## 7. Class B Subnetting Practice

For Class B examples, the interesting octet is the third octet.

### Example 1: 172.16.35.10/20

**Step 1:** Find the subnet mask.

`/20 = 255.255.240.0`

**Step 2:** Calculate the block size.

`256 − 240 = 16`

**Step 3:** Identify the third-octet ranges.

`0–15, 16–31, 32–47, 48–63, ...`

**Step 4:** Find where the given third octet belongs.

The third octet is 35, which belongs to 32–47.

**Answers:**

- Network address: `172.16.32.0`
- Broadcast address: `172.16.47.255`
- First usable IP: `172.16.32.1`
- Last usable IP: `172.16.47.254`
- Usable hosts: 4,094

### Example 2: 172.16.70.25/20

- Subnet mask: `255.255.240.0`
- Block size: 16
- Third-octet range: 64–79

**Answers:**

- Network address: `172.16.64.0`
- Broadcast address: `172.16.79.255`
- First usable IP: `172.16.64.1`
- Last usable IP: `172.16.79.254`
- Usable hosts: 4,094

### Example 3: 172.16.130.50/18

**Step 1:** Subnet mask.

`255.255.192.0`

**Step 2:** Block size.

`256 − 192 = 64`

**Step 3:** Third-octet ranges.

`0–63, 64–127, 128–191, 192–255`

**Step 4:** Identify the range.

130 belongs to 128–191.

**Answers:**

- Network address: `172.16.128.0`
- Broadcast address: `172.16.191.255`
- First usable IP: `172.16.128.1`
- Last usable IP: `172.16.191.254`
- Usable hosts: 16,382

### Example 4: 172.20.100.25/20

- Subnet mask: `255.255.240.0`
- Block size: 16
- Third-octet range: 96–111

**Answers:**

- Network address: `172.20.96.0`
- Broadcast address: `172.20.111.255`
- First usable IP: `172.20.96.1`
- Last usable IP: `172.20.111.254`
- Usable hosts: 4,094

### Example 5: 172.20.150.75/18

- Subnet mask: `255.255.192.0`
- Block size: 64
- Third-octet range: 128–191

**Answers:**

- Network address: `172.20.128.0`
- Broadcast address: `172.20.191.255`
- First usable IP: `172.20.128.1`
- Last usable IP: `172.20.191.254`
- Usable hosts: 16,382

### Example 6: 172.20.200.100/19

- Subnet mask: `255.255.224.0`
- Block size: 32
- Third-octet range: 192–223

**Answers:**

- Network address: `172.20.192.0`
- Broadcast address: `172.20.223.255`
- First usable IP: `172.20.192.1`
- Last usable IP: `172.20.223.254`
- Usable hosts: 8,190

## 8. Special CIDR Prefixes

### /31

- Contains 2 IPv4 addresses.
- Commonly used on point-to-point links.
- Both addresses can be used by the endpoints under RFC 3021.

### /32

- Identifies one exact IPv4 address.
- Used for host routes and loopback addresses.

## 9. Quick Subnetting Checklist

When solving a subnetting problem, follow this order:

1. Identify the CIDR prefix.
2. Calculate host bits: `32 − prefix`.
3. Determine the subnet mask.
4. Identify the interesting octet.
5. Calculate block size: `256 − interesting octet`.
6. Write the subnet boundaries.
7. Find the range containing the given IP.
8. The beginning of the range is the network address.
9. The end of the range is the broadcast address.
10. Add 1 to the network address for the first usable IP.
11. Subtract 1 from the broadcast address for the last usable IP.
12. Calculate usable hosts: `2^(host bits) − 2`.

## 10. Completion

Completed the IPv4 subnetting lessons covering CIDR, subnet masks, host calculations, and Class C and Class B subnetting exercises.

- Day 13: Subnetting Part 1
- Day 14: Subnetting Part 2
- Final review quiz: 8/8

**Status: Completed**
