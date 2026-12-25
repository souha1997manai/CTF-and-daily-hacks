# Daily Hack #55: Decrypt the Ransom Note

* **Platform:** HackerDNA
* **Date:** August 10, 2026
* **Category:** Digital Forensics & IR
* **Difficulty:** 3 / 5 

---

## Mission Briefing

> Ransomware dropped a base64 'note' file on an infected workstation. The decryptor sample shows the note was scrambled with a single-byte XOR before being base64-encoded. Find the byte, peel both layers, and submit the recovered flag (`HDNA{...}`).

**Input:**
```text
CgYMAzkxKywLLicdIDs2Jx06LTAddnA/
```
The core concept of this challenge is layered obfuscation reversed with a known-plaintext attack.  
---

## Solution Steps

To recover the flag, the encoding layers must be reversed in order: **Base64 decode first**, then **single-byte XOR**. (de-crypt)

### 1. Decode from Base64

### 2. Identify the Single-Byte XOR Key
Let's look at the first 4 Base64 characters (CgYM):   Base64 encodes 4 characters into 3 bytes (24 bits).
Decoding CgYM gives these 3 bytes in hex, decimal, and binary:0x0A (decimal 10) = 00001010x06 (decimal 6) = 000001100x0C (decimal 12) = 000011003. 

The mission briefing tells us the flag starts with HDNA{. Using the ASCII table, the first 3 letters (H, D, N) are:   'H' = 0x48 (decimal 72) = 01001000'D' = 0x44 (decimal 68) = 01000100'N' = 0x4E (decimal 78) = 01001110
Now we XOR each decoded byte with the expected flag byte bit-by-bit:Byte 1 (0x0A ^ 'H'):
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
### To Remember:

<img width="1312" height="767" alt="image" src="https://github.com/user-attachments/assets/2835a2a5-01b1-465d-9e24-8d5db8cbc6a1" />


Order matters (peeling layers): Encoding and scrambling wrap data like an onion, you gotta undo the outermost layer first. 
Here, the data was XORed first and Base64-encoded second, so you have to Base64-decode first, then XOR second. 
XOR is its own inverse: Applying the same XOR key twice returns the original data (Plaintext ^ Key = Ciphertext, and Ciphertext ^ Key = Plaintext). 
Because of that symmetry, knowing any piece of the expected output lets you solve directly for the key: Ciphertext ^ Plaintext = Key.Bytes vs. representations: Computers store raw bytes, while humans and tools display them differently—0x42 (hex), 66 (decimal), and B (ASCII) are the exact same byte. 
Knowing which format a tool expects saves you from getting stuck on a right answer typed the wrong way.   

XOR is reversible: Ciphertext ^ Plaintext = Key. Knowing even a few bytes of the expected output (like HDNA{) unlocks the whole message.

Watch input formats: Always check whether a tool reads keys as raw ASCII (B), hex (0x42), or decimal (66).
