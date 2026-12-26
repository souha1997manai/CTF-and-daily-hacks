# Daily Hack #4 — What file is this, really?

- **Platform:** HackerDNA
- **Category:** Digital Forensics & Incident Response
- **Difficulty:** Easy 
- **Artifact:** `avatar.png` (claimed to be PNG)
  
## Mission Briefing

A user uploaded a file named `avatar.png`. Because a legitimate PNG begins with the `89 50 4E 47` signature, the objective was to inspect the file's raw header bytes and determine what file type it actually was.

## Investigation & Methodology

1. **Inspect Leading Magic Bytes**
   - Opened the Hex View and read the first bytes at offset `0x00000000`: `4D 5A` (ASCII `MZ`).
2. **Compare with Reference Signatures**
   - Matched `4D 5A` against the byte reference table instead of trusting the `.png` extension.
   - Confirmed it did not match PNG (`89 50 4E 47`), JPEG (`FF D8 FF`), nor PDF (`25 50 44 46`).
3. **Identify True Format**
   - Recognized `4D 5A` / `MZ` as a Windows executable signature (PE/MZ, typically `.exe`/`.dll`).

## Signature Reference

| Hex Header | ASCII | File Type |
| :--- | :--- | :--- |
| `89 50 4E 47` | `.PNG` | PNG image |
| `FF D8 FF` | `...` | JPEG image |
| `25 50 44 46` | `%PDF` | PDF document |
| `4D 5A` | `MZ` | Windows executable (PE/MZ) |

- **Observed Header:** `4D 5A` 

## Possible Attacks & Real-World Harm (Extension Spoofing)

Disguising an executable as a benign file type (such as `avatar.png`) is a classic **masquerading / file-type spoofing** technique used in both web upload attacks and social engineering:

- **Upload Filter Bypass & Stored Malware:** If an application only checks extensions or `Content-Type` headers, an attacker can upload a malicious binary and host it on a trusted domain. Even if browsers won't render it as an image, direct downloads, automated pipelines, or misconfigured servers can expose users to it.
- **Remote Code Execution (RCE) via Misconfigured Serving:** If the upload directory allows script/binary execution or if another service/extractor processes the file as an executable or archive, it can lead to server compromise.
- **Social Engineering & User Execution:** In phishing, chat, or shared-drive workflows, users who trust a harmless name or icon may double-click or run it elsewhere (for instance, after a double extension like `invoice.pdf.exe` or a companion downloader), triggering infostealers, ransomware, or backdoors.
- **Supply-Chain & Scanner Evasion:** Naive scanners or ingestion scripts that skip "image" assets can miss staged payloads, delaying detection and incident response.

## Security Takeaways & Remediation

- **Extension spoofing is trivial:** Attackers can rename an executable to `avatar.png` to bypass naive filename or `Content-Type` checks.
- **Server-side validation:** Verify magic bytes and parse/re-encode media on the server rather than trusting client-supplied metadata.
- **Strict allowlists & isolation:** Restrict upload directories so files cannot be executed, and enforce strict MIME/type allowlists.
## What I Learned

This challenge reinforced a core incident-response habit: **never treat a filename as proof of identity**, and start file triage at offset `0` in hex/ASCII.
