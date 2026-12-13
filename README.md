# DomainGuard — Bulk SPF, DKIM, DMARC & DNSBL Checker

Free zero-storage bulk cold-email DNS deliverability checker (MxToolbox alternative).

## What It Checks

DomainGuard inspects up to **50 domains** in a single batch directly via **Cloudflare DNS-over-HTTPS (DoH)** without storing domains or logs:

- **Recursive SPF Lookup Count:** Traces `include:`, `redirect=`, `a`, `mx`, and `ptr` mechanisms recursively to flag the RFC 7208 **10-DNS-lookup limit** (`permerror`) before cold-email campaigns land in spam.
- **DMARC Policy Audit:** Parses `_dmarc` TXT records and flags `p=none`, `p=quarantine`, or `p=reject`, along with alignment and `pct` enforcement.
- **DKIM Selector Verification:** Checks common and custom DKIM selectors for valid public keys.
- **DNSBL Blacklist Screening:** Screens domains and mail hosts against major DNS blocklists.

## Links

- **Bulk DMARC & SPF Checker:** https://dns.cadencetick.xyz/bulk-dmarc-spf-checker
- **MxToolbox Alternative:** https://dns.cadencetick.xyz/mxtoolbox-alternative
- **Main App:** https://dns.cadencetick.xyz/
