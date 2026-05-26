# WHOIS

Domain and IP registration information via `/usr/bin/whois`.

---

## What it does

Queries WHOIS servers for registration details on a domain name or IP address. Output is color-coded with labeled fields extracted from the raw response.

---

## Interface

| Element | Description |
|---------|-------------|
| Domain/IP field | Input. Press Return to query. |
| History menu | Recent queries (clock icon) |
| Export (↑) | Save raw WHOIS output as `.txt` |
| Lookup / Cancel | Run query; red Cancel while running |

---

## Output Format

Fields with a `key: value` structure are parsed and displayed in two columns:
- **Label** (bold, accent color) — field name from the WHOIS response
- **Value** — field content, selectable for copy

Comment lines starting with `%` or `#` are shown in gray. Unstructured lines display as-is.

---

## Common Fields

| Field | Content |
|-------|---------|
| Domain Name | Registered domain |
| Registrar | Registrar company name |
| Creation Date | When the domain was first registered |
| Updated Date | Last modification date |
| Registry Expiry Date | When registration expires |
| Name Server | Authoritative DNS servers |
| Registrant | Owner name/org (may be redacted under GDPR) |
| Admin Email | Administrative contact (may be privacy-protected) |

---

## Tips

- IP address WHOIS returns ASN, org, and abuse contact information
- For domains under GDPR, many registrant fields will show "Redacted for Privacy"
- Export the raw output if you need to preserve exact formatting for reporting
- Compare Creation Date with the domain's claimed age to spot newly registered lookalike domains
