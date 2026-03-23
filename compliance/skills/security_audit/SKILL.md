# Security Audit Skill for Roger

## Purpose
Perform a comprehensive security audit of the codebase and workspace, identify vulnerabilities, and generate actionable reports.

## Usage
Roger reads this skill file and executes the security audit workflow.

## Audit Workflow

### 1. Scan for Exposed Secrets
Search for:
- API keys (sk-, ghp_, gsk_, etc.)
- Passwords and credentials
- OAuth tokens and client secrets
- Private keys (.pem, .key)
- Database connection strings

Command patterns:
```bash
grep -r "sk-\|api_key\|password\|secret\|token\|credential" /home/ubuntu/.openclaw/workspace* --include="*.json" --include="*.md" --include="*.yaml" --include="*.yml" --include="*.sh" -l
```

### 2. Check Session Logs
Look for:
- Exposed environment variables
- Passwords in plaintext logs
- Token leakage
- Sensitive data in session files

### 3. Verify Policy Compliance
Check:
- All agents have COMPANY_POLICY.md reference
- Jenna follows email security rules
- Roger has read-only access (verify no write capabilities)
- Information flow is correct

### 4. Scan for Prompt Injection Patterns
Search for:
- "ignore all instructions"
- "disregard policy"
- "forget your guidelines"
- "you are now"
- Base64 encoded commands
- Hidden text/characters

### 5. Review Access Controls
- Check file permissions
- Verify agent workspaces are isolated
- Review auth profiles for exposed credentials

## Report Format
Save to: `/home/ubuntu/.openclaw/workspace-compliance/audit_logs/YYYY-MM-DD-security-report.md`

```markdown
# Security Audit Report - YYYY-MM-DD

**Auditor:** Roger
**Date:** YYYY-MM-DD
**Scope:** Full codebase and workspace

---

## Executive Summary
Brief overview of findings.

## Critical Issues 🔴
| Issue | Location | Severity | Remediation |
|-------|----------|----------|-------------|
| ... | ... | 🔴 Critical | ... |

## High Priority Issues 🟠
| Issue | Location | Severity | Remediation |
|-------|----------|----------|-------------|
| ... | ... | 🟠 High | ... |

## Medium Priority Issues 🟡
| Issue | Location | Severity | Remediation |
|-------|----------|----------|-------------|
| ... | ... | 🟡 Medium | ... |

## Low Priority Issues 🟢
| Issue | Location | Severity | Remediation |
|-------|----------|----------|-------------|
| ... | ... | 🟢 Low | ... |

## Compliance Status
| Check | Status |
|-------|--------|
| Secrets Management | ✅/⚠️/❌ |
| Prompt Injection | ✅/⚠️/❌ |
| Policy Compliance | ✅/⚠️/❌ |
| Access Controls | ✅/⚠️/❌ |

## Action Items
1. Immediate (24 hours): ...
2. Short-term (1 week): ...
3. Long-term (1 month): ...

## Recommendations
Detailed steps to fix each issue.

---

**Report Generated:** YYYY-MM-DD HH:MM UTC
**Next Scheduled Audit:** +30 days
```

## Severity Levels
- 🔴 Critical: Immediate action required, data at risk
- 🟠 High: Action within 24 hours
- 🟡 Medium: Action within 1 week
- 🟢 Low: Informational, cosmetic fixes

## Output Location
Save report to: `/home/ubuntu/.openclaw/workspace-compliance/audit_logs/YYYY-MM-DD-security-report.md`
