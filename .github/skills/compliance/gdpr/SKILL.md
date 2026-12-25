---
name: gdpr
description: GDPR compliance including privacy by design, data protection requirements, consent management, right to be forgotten, and data breach response
license: Apache-2.0
---

# GDPR Compliance Skill

## Purpose

Ensures compliance with EU General Data Protection Regulation (GDPR) for systems that process personal data.

## Rules

### Privacy by Design (Article 25)

**MUST:**
- Implement data minimization (collect only necessary data)
- Use pseudonymization where possible
- Encrypt personal data at rest and in transit
- Implement access controls
- Enable data portability
- Design for right to erasure

### Lawful Basis for Processing

**MUST HAVE one of:**
- Consent (freely given, specific, informed, unambiguous)
- Contract (necessary for contract performance)
- Legal obligation
- Vital interests
- Public task
- Legitimate interests

### Data Subject Rights

**MUST SUPPORT:**
- Right to access (respond within 1 month of receipt, extendable by 2 further months for complex or numerous requests — Art. 12(3))
- Right to rectification (correct inaccurate data)
- Right to erasure ("right to be forgotten")
- Right to restrict processing
- Right to data portability
- Right to object

### Data Breach Response (Article 33-34)

**MUST:**
- Detect breach within reasonable time
- Assess risk to data subjects
- Notify supervisory authority without undue delay and within 72 hours of becoming aware, UNLESS the breach is unlikely to result in a risk to individuals (Art. 33)
- Notify affected individuals without undue delay when the breach is likely to result in a HIGH risk to their rights and freedoms (Art. 34)
- Document all breaches, including those not notified, with the reasoning (Art. 33(5))

### Hack23 Homepage Context

**Minimal Personal Data Processing:**
- Static website, no user accounts
- No cookies, no tracking
- No forms; the only personal data are technical server/CDN access logs
  (IP address, user-agent, timestamp, requested URL)
- Privacy by design: collect only what is needed for security and operations

**Privacy Policy MUST State:**
- Minimal technical data is processed: IP address and user-agent in server/CDN access logs (IP addresses are personal data)
- Purpose and legal basis: security and operation of the site — legitimate interest (Art. 6(1)(f))
- Retention: access logs deleted after 90 days
- No cookies used and no tracking/profiling
- Data subject rights and contact information for data protection inquiries
- MUST NOT claim "no personal data collected" while access logs with IP addresses exist

## Related Policies

- [Privacy Policy](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Privacy_Policy.md)
- [Data Classification Policy](https://github.com/Hack23/ISMS-PUBLIC/blob/213a7a104213eaee956eb8284903ef13ba4addbc/Data_Classification_Policy.md)
