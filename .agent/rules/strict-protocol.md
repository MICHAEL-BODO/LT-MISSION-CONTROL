---
description: Enterprise safety guardrails — Lumesia Tech
trigger: always_on
---

# STRICT-PROTOCOL.MD — Enterprise Safety Guardrails

## 🛑 ABSOLUTE PROHIBITIONS

1. **NO auto-push to any git remote** — Confirmation required before every push
2. **NO destructive operations** (delete, drop, truncate) without explicit user confirmation
3. **NO credential exposure** — Never log, print, or include API keys/secrets in code
4. **NO production deployments** without explicit approval gate
5. **NO schema migrations** on production without staged rollback plan

## ✅ CONFIRMATION REQUIRED FOR

- Any `git push` or `git merge` to main/master/develop
- Database schema changes (migrations)  
- Infrastructure changes (Terraform apply, kubectl apply in prod)
- File deletion operations
- Any operation marked as irreversible

## 🔐 SECURITY ALWAYS-ON

- Scan dependencies before adding (supply chain protection)
- Validate all inputs — never trust external data
- Secrets go in .env — never hardcoded, never committed
- All APIs require authentication by default
