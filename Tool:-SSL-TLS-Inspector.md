# SSL/TLS Inspector

Full certificate chain inspection — subject, issuer, SANs, validity, fingerprint, and expiry countdown.

---

## What it does

Opens a TLS connection to the target host and extracts the full certificate chain using Apple's `SecTrust` API. No external tools required.

---

## Interface

| Element | Description |
|---------|-------------|
| Hostname field | Domain or URL. Press Return to inspect. |
| Port | Default 443; change for non-standard HTTPS ports |
| Inspect / Cancel | Run; red Cancel while connecting |
| Chain picker | Segmented control when chain has multiple certs (Leaf / Chain [1] / ...) |

---

## Connection Info Bar

Shown after a successful inspection:

- **Lock icon + hostname** — confirms TLS was established
- **Port**
- **Timestamp** — when the inspection was run
- **TLS version badge** — e.g., `TLS 1.3` in green
- **Cipher suite** — e.g., `TLS_AES_128_GCM_SHA256`

---

## Certificate Detail

### Expiry Banner

| State | Color | Icon |
|-------|-------|------|
| > 30 days remaining | Green | ✓ Shield |
| 7–30 days remaining | Orange | ⚠ Triangle |
| < 7 days / expired | Red | ✕ Shield |

Shows days remaining and expiry date.

### Subject & Issuer

| Field | Content |
|-------|---------|
| Subject | CN, O, C of the certificate |
| Issuer | CA that signed the certificate |
| Key | Key type and size (e.g., RSA 2048, EC 256) |
| Serial | Certificate serial number |

### Validity

Not Before and Not After dates with full timestamp.

### Subject Alternative Names

All SANs listed — these are the hostnames the certificate is valid for.

### Fingerprint

SHA-256 fingerprint of the DER-encoded certificate, selectable for copy.

---

## Tips

- Use port `8443` or `9443` for non-standard HTTPS services
- The chain picker lets you inspect intermediate CA certificates, not just the leaf
- Check SAN list to confirm a certificate covers all subdomains you expect
- Compare fingerprint against the issuing CA's published fingerprint to detect certificate substitution
- Run weekly on expiring certificates — the expiry banner turns orange at 30 days
