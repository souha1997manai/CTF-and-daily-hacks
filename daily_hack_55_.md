# Daily Hack #55: Decrypt the Ransom Note

* **Date:** August 10, 2026
* **Category:** Digital Forensics & IR
* **Difficulty:** 3 / 5 (`•••○○`)
* **Estimated Time:** ~5 min
* **Reward:** +5 XP

---

## Mission Briefing

> Ransomware dropped a base64 'note' file on an infected workstation. The decryptor sample shows the note was scrambled with a single-byte XOR before being base64-encoded. Find the byte, peel both layers, and submit the recovered flag (`HDNA{...}`).

**Input:**
```text
CgYMAzkxKywLLicdIDs2Jx06LTAddnA/
```

---

## Solution Steps

To recover the flag, the encoding layers must be reversed in order: **Base64 decode first**, then **single-byte XOR**.

### 1. Decode from Base64
Applying the **`From Base64`** operation yields scrambled, mostly non-printable bytes:
```text
···91+,%.·· ;6'·:-0·vp?
```

### 2. Identify the Single-Byte XOR Key
Using a known-plaintext attack with the flag prefix `HDNA{`:
* First 3 bytes of the Base64-decoded string (`CgYM`): `0x0A`, `0x06`, `0x0C`
* First 3 bytes of `HDNA{` (`HDN`): `0x48`, `0x44`, `0x4E`
* XORing each pair gives the same key byte:
  * $0x0A \oplus 0x48 = 0x42$
  * $0x06 \oplus 0x44 = 0x42$
  * $0x0C \oplus 0x4E = 0x42$

The byte `0x42` (`66` in decimal) corresponds to the ASCII character **`B`**.

### 3. Apply XOR Key
Since the HackerDNA recipe tool treats the XOR key field as an ASCII character string, adding the **`XOR`** operation with key **`B`** cleanly decodes the payload.

---

## Recipe Used
1. **From Base64**
2. **XOR** — Key: `B`

---

## Flag
```text
HDNA{single_byte_xor_42}
```