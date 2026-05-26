# DNS Lookup

DNS record queries via `/usr/bin/dig` with support for all common record types.

---

## What it does

Runs `dig` against a hostname or IP and displays the formatted response, including the record values, TTL, and authoritative server information.

---

## Interface

| Element | Description |
|---------|-------------|
| Domain field | Hostname or IP. Press Return to query. |
| Record type | A, AAAA, MX, TXT, NS, CNAME, SOA, PTR, ANY |
| History menu | Recent queries |
| Export (↑) | Save raw dig output as text |

---

## Record Types

| Type | Returns |
|------|---------|
| A | IPv4 address(es) |
| AAAA | IPv6 address(es) |
| MX | Mail exchange servers with priority |
| TXT | Text records (SPF, DKIM, DMARC, verification tokens) |
| NS | Authoritative nameservers |
| CNAME | Canonical name alias |
| SOA | Start of Authority (serial, refresh, retry, expire) |
| PTR | Reverse DNS lookup (use an IP address as input) |
| ANY | All available records (may be blocked by some resolvers) |

---

## Output Format

Results are displayed in a monospaced panel with:
- Section headers in accent color
- Record values selectable for copy
- Raw dig output preserving all detail

---

## Tips

- Use **PTR** with an IP address to find the reverse DNS hostname
- **TXT** on a domain reveals SPF/DKIM/DMARC configuration for email security auditing
- **SOA** serial number lets you verify if a zone change has propagated
- If results differ from expected, the local resolver cache may be stale — check with a different resolver by editing your DNS settings
