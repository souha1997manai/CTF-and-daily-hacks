<div align="center">

# Daily Hack #95 — Who Signs Your Token

![Platform](https://img.shields.io/badge/Platform-HackerDNA-0f172a?style=flat-square)
![Category](https://img.shields.io/badge/Category-Cryptography-2563eb?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-16a34a?style=flat-square)
![Date](https://img.shields.io/badge/Date-Sep%2021%2C%202026-64748b?style=flat-square)

</div>

---

| **Challenge** | [HackerDNA](https://hackerdna.com) — Daily Hack #95 |

| **Core Concept** | JWT Header Parameters & Key Verification (`jku`) |

> [!NOTE]
> **Mission Briefing:** Caldera's shipment API accepts signed JSON Web Tokens (JWTs) from partner carriers. Instead of maintaining a hardcoded list of trusted public keys, the verification library reads the key's location directly from a header field inside the token itself. Three different hostnames appear in the token—identify which one the verifier contacts to fetch the signing key.

---

## 🔍 Decoded Token

### Header
```json
{
  "alg": "RS256",
  "typ": "JWT",
  "jku": "[https://jwks.brightway-cdn.example/keys/prod.json](https://jwks.brightway-cdn.example/keys/prod.json)",
  "kid": "prod-2026-08"
}
```

### Payload
```json
{
  "iss": "[https://auth.brightway.example](https://auth.brightway.example)",
  "aud": "[https://api.caldera.example](https://api.caldera.example)",
  "sub": "partner:brightway-freight",
  "scope": "shipments:read shipments:write",
  "iat": 1789981200,
  "exp": 1789984800
}
```

---

## 🧠 Analysis: Three Hosts, Three Jobs

| Hostname | Field | Location | Role |
| :--- | :--- | :--- | :--- |
| `auth.brightway.example` | `iss` (Issuer) | Payload | Identifies who *claims* to have issued the token. |
| `api.caldera.example` | `aud` (Audience) | Payload | Identifies the intended recipient of the token. |
| `jwks.brightway-cdn.example` | `jku` (JWK Set URL) | Header | Points to the URL hosting the JSON Web Key Set (public keys) used to verify the signature. |

**Why the other fields aren't used to fetch the key:**
- **`iss` and `aud` live in the signed payload:** Checking `iss` before verifying the signature would be circular logic—you cannot trust any claim in the body until the signature is verified.
- **`kid` (`prod-2026-08`) only names the key:** It tells the verifier *which* key to select, not *where* to download it.
- **`jku` specifies the key source:** Defined in RFC 7515, this standard JWS header parameter tells the verifier the URL where the JSON Web Key Set (JWKS) can be fetched.
In a JSON Web Token (JWT), three different hostnames appear in this exercise:   auth.brightway.example (from the iss / issuer field in the payload) — identifies who claims to have issued the token.   api.caldera.example (from the aud / audience field in the payload) — identifies who the token is intended for.   jwks.brightway-cdn.example (from the jku field in the header) — stands for JWK Set URL.   According to the JWT specification (RFC 7515), jku is a standard header parameter that tells the verifier the URL where it can fetch the JSON Web Key Set (public keys) used to verify the token's signature. Because the briefing states that the library reads where to fetch the key directly from the token's header, the verifier will go to the host specified in jku.   
---

## 🚩 Answer

jwks.brightway-cdn.example


### 🧭 Step-by-Step Approach & Explanation

1. **Read the prompt clue:** The briefing states that the verifier reads where to fetch the public key directly from a **header field** in the token—meaning we can focus on the JWT **Header** rather than the Payload.
2. **Decode the JWT (Header & Payload):** Remember that a JWT is Base64URL-encoded, not encrypted, so both sections can be read immediately without a key.
3. **List all three hostnames:**
   - `auth.brightway.example` (`iss` — Payload)
   - `api.caldera.example` (`aud` — Payload)
   - `jwks.brightway-cdn.example` (`jku` — Header)
4. **Eliminate the payload claims (`iss` and `aud`):**
   - `iss` (issuer) only *claims* who created the token, and `aud` (audience) says who the token is meant for.
   - Verifying a signature requires fetching the key *first*; you cannot safely rely on payload claims before the signature has been verified.
5. **Distinguish `kid` from `jku` in the header:**
   - `kid` (`prod-2026-08`) is just a key ID label—it names a key but gives no URL.
   - `jku` (**JWK Set URL**) is the exact RFC 7515 header parameter that points the verifier to the remote key set (`https://jwks.brightway-cdn.example/keys/prod.json`).
6. **Extract the hostname:** Taking the host from the `jku` URL gives **`jwks.brightway-cdn.example`**.

---

## 🛡️ Security Takeaway & Remediation

> [!WARNING]
> **Critical Vulnerability:** Blindly trusting the `jku` header in an unverified JWT allows attackers to control where the server fetches its verification keys.

1. **Signature Forgery (Auth Bypass):** An attacker can generate their own RSA key pair, host the public key on a server they control, point `jku` to that URL, and sign arbitrary tokens (e.g., forging `shipments:write` access).
2. **Server-Side Request Forgery (SSRF):** Because the server fetches the URL specified in `jku`, an attacker can trick the API into making HTTP requests to internal or unintended endpoints.

### How to fix it
- **Never trust `jku` directly** from an untrusted token header.
- **Enforce a strict allowlist** of approved JWKS domains/URLs on the server side.
- **Best practice:** Pre-configure or pin trusted public keys locally, or map known issuers (`iss`) to hardcoded JWKS URLs in server configuration instead of letting the token dictate its own key source.

---

## 📚 References

- Challenge Source: [HackerDNA](https://hackerdna.com) — Daily Hack #95
- [RFC 7515 — JSON Web Signature (JWS) (`jku` Header Parameter)](https://datatracker.ietf.org/doc/html/rfc7515#section-4.1.2)
- [RFC 7517 — JSON Web Key (JWK)](https://datatracker.ietf.org/doc/html/rfc7517)

---
<img width="1024" height="744" alt="image" src="https://github.com/user-attachments/assets/da744fb5-59a4-41ff-823f-361b547cbb2e" />


<div align="center">

[← Back to Repository](./README.md)

</div>
