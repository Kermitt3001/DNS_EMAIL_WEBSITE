# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **documentation-only repository** — there is no source code, build system, or tests. It contains a single `README.md` that serves as a step-by-step guide for self-hosting a DNS server, email server, and WordPress website on a VPS (Debian 12 / Hetzner).

## Topics Covered in README.md

- **BIND9** DNS server setup, zone configuration, and DNSSEC signing (KSK/ZSK keys)
- **Postfix + Dovecot** mail server with SPF, DKIM, DMARC, TLS (Let's Encrypt), and SendGrid relay fallback
- **Apache2 + WordPress** with MariaDB, PHP, SSL certificates, and security hardening

## Conventions

- All configuration examples use placeholder tokens: `<YOUR_DOMAIN>`, `<YOUR_IP>`, `<your_USER>`, `<YOUR_SENDGRID_API_KEY>` — replace these with real values when applying configs.
- DNS zone files require DNSSEC re-signing after any change when DNSSEC is active.
- Trailing dots in DNS records (e.g. CNAME values) are mandatory.
