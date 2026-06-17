# Web Security Resources

## Quick Reference

### OWASP Top 10 (2021)
1. Broken Access Control
2. Cryptographic Failures
3. Injection
4. Insecure Design
5. Security Misconfiguration
6. Vulnerable and Outdated Components
7. Identification and Authentication Failures
8. Software and Data Integrity Failures
9. Security Logging and Monitoring Failures
10. Server-Side Request Forgery

### Data Privacy Compliance Checklist (Adapted from Clinical Trials)

- [ ] Implement data minimization: collect only what you need
- [ ] De-identify/pseudonymize PII at ingestion
- [ ] Encrypt data in transit (TLS 1.3) and at rest (AES-256)
- [ ] Provide granular, revocable consent mechanisms
- [ ] Define and enforce data retention policies
- [ ] Map data flows to controller/processor roles (GDPR-style)
- [ ] Support data subject rights (access, rectification, deletion, portability)
- [ ] Conduct privacy impact assessments for new features
- [ ] Use secure/sandboxed environments for sensitive data processing
- [ ] Implement breach notification procedures
- [ ] Maintain audit logs for all data access
- [ ] Use differential privacy for analytics

### Security Headers Checklist
```
Content-Security-Policy: default-src 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## Tools

| Tool | Purpose |
|------|--------|
| OWASP ZAP | Automated security scanning |
| Burp Suite | Web app penetration testing |
| Snyk | Dependency vulnerability scanning |
| SonarQube | Static code analysis |
| Certbot | TLS certificate management |

---

*Contributions welcome! See [CONTRIBUTING.md](../community/CONTRIBUTING.md)*
