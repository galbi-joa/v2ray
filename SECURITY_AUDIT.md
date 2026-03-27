# Security Audit Report: 233boy/v2ray

**Audit Date:** 2026-03-27
**Scope:** Full source code review of all shell scripts
**Auditor:** Automated security analysis

## Summary

This is a V2Ray installation/management script. After reviewing every source file, **no intentional data exfiltration, backdoors, or malicious networking** was found. However, several significant security hygiene issues exist that create a large attack surface.

## Findings

### CRITICAL / HIGH Severity

#### 1. TLS Certificate Verification Disabled on All Downloads
- **Files:** `install.sh:105`, `src/init.sh:58`
- **Issue:** `wget --no-check-certificate` is used for every download, disabling TLS verification
- **Impact:** All downloads are vulnerable to Man-in-the-Middle (MITM) attacks. An attacker on the network could replace binaries with malicious versions.
- **Recommendation:** Remove `--no-check-certificate` flag

#### 2. No Integrity Verification on Downloaded Binaries
- **Files:** `install.sh:161-188`, `src/download.sh:22-82`
- **Issue:** V2Ray core, jq, and Caddy binaries are downloaded and executed without hash/checksum/signature verification
- **Impact:** Combined with finding #1, a MITM attacker could inject backdoored binaries
- **Recommendation:** Verify SHA256 checksums against published digests

#### 3. Everything Runs as Root
- **Files:** `install.sh:35`, `src/systemd.sh:14`
- **Issue:** Script requires root, and the V2Ray service runs as `User=root`
- **Impact:** Any compromise results in full root access
- **Recommendation:** Run V2Ray service as a dedicated unprivileged user

#### 4. Unsafe `export` from Remote Response
- **Files:** `install.sh:192-193`, `src/core.sh:128-129`
- **Issue:** `export "$(_wget ... | grep ip=)"` directly exports parsed remote content into the shell environment
- **Impact:** If DNS is hijacked, the response could contain shell injection payloads
- **Recommendation:** Validate the response matches an IP address pattern before exporting

### MEDIUM Severity

#### 5. Self-Update Executes Remote Code
- **File:** `src/core.sh:1443-1446`
- **Issue:** The reinstall/update mechanism downloads and executes code from GitHub without verification
- **Recommendation:** Add signature verification for script updates

#### 6. Unquoted Variables Throughout
- **Issue:** Variables are frequently used unquoted in file operations (`rm -rf $tmpdir`, `cp -rf $PWD/*`)
- **Impact:** Path injection risk if any paths contain spaces or special characters
- **Recommendation:** Quote all variable expansions

#### 7. QR Code Feature Leaks Config URL
- **File:** `src/core.sh:1614`
- **Issue:** `https://233boy.github.io/tools/qr.html#${is_url}` sends the full proxy configuration URL (including UUIDs/passwords) to an external web page
- **Impact:** Proxy credentials may be logged or cached by the external service
- **Recommendation:** Generate QR codes locally only (using qrencode)

### LOW Severity

#### 8. Obfuscated Promotional Link
- **File:** `src/core.sh:1596-1601`
- **Issue:** Variables are unset then used to construct a URL (`getjms.com`) - obfuscated promotional content
- **Impact:** Not malicious, but deceptive

## Networking Destinations

All URLs contacted by the scripts:

| URL | Purpose | Verdict |
|-----|---------|---------|
| `https://one.one.one.one/cdn-cgi/trace` | Get server IP | Legitimate (Cloudflare) |
| `https://one.one.one.one/dns-query` | DNS check | Legitimate (Cloudflare DoH) |
| `https://github.com/v2fly/v2ray-core/releases/...` | Download V2Ray | Legitimate |
| `https://github.com/233boy/v2ray/releases/...` | Download script | Legitimate |
| `https://github.com/jqlang/jq/releases/...` | Download jq | Legitimate |
| `https://github.com/caddyserver/caddy/releases/...` | Download Caddy | Legitimate |
| `https://github.com/Loyalsoldier/v2ray-rules-dat/...` | Download geo data | Legitimate |
| `https://api.github.com/repos/.../releases/latest` | Version check | Legitimate |
| `https://233boy.github.io/tools/qr.html#...` | QR code generation | **Leaks config URL** |

## Conclusion

No malicious intent detected. The script is a legitimate V2Ray management tool with poor security practices, primarily around download verification and privilege management. The most critical issue is the disabled TLS certificate checking combined with no binary integrity verification, which creates a viable attack vector for network-level adversaries.
