**Daily Hack #50: Decode the Beacon Label / HackerDNA**
Today's hack was quite easy , but contained valuable knowledge for DFIR and PCAP analysis practices , that's why I took some notes .
Spotting a suspicious DNS subdomain in a packet capture and decoding it from Base64 to reveal the exfiltration hostname

* **Category:** Digital Forensics & Incident Response (DFIR)
* **Difficulty:** easy
* **Tools/Techniques:** Base64 Decoding, DNS Analysis

Decoding Base64 takes seconds, but understanding why it matters is the real lesson. Attackers frequently encode data in DNS subdomains (DNS tunneling) to blend malicious traffic into normal network requests and bypass basic firewall rules. Unusually long subdomains or high entropy in DNS logs are always worth a closer look.

## 1. Scenario
While reviewing a packet capture (PCAP), I spotted a suspicious DNS subdomain label that appeared to be Base64-encoded. The goal was to decode the string to identify the external hostname the malware is using for data exfiltration.

## 2. Investigation
**Encoded Input:**
`ZHJvcC5ldmlsLWNkbi5leGFtcGxl`

**Why it looks like Base64:**
- Use of alphanumeric characters (`A-Z`, `a-z`, `0-9`).
- The length is a multiple of 4 (28 characters).

## 3. Solution
I decoded the string using Base64.

## 4. Key Takeaway 
In a real world context, Attackers frequently use **DNS tunneling** or **Base64-encoded subdomains** to blend malicious traffic into normal network activity and bypass basic firewalls. As an analyst, **unusual subdomain lengths** or **high entropy in DNS logs** are **strong indicators to investigate further**.
