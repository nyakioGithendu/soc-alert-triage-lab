# Alert 01 – Suspicious Login (New Country)
## 1. Alert Summary

Alert triggered due to successful login from a new geographic location (Russia) at 03:12 AM for user j.smith. User normally logs in from the UK.

## 2. Raw Log Evidence

Event ID: 4624
Logon Type: 10
Account Name: j.smith
Source Network Address: 185.203.116.45
Authentication Package: Negotiate
MFA Status: Success
Timestamp: 2025-03-14 03:12:04

## 3. Initial Triage Questions
- Has user travelled recently?
- Has this IP been seen before?
- Any failed attempts prior?
- Is device fingerprint known?


## 4. Investigation Steps
1. Reviewed historical login patterns.
2. Checked for multiple failed attempts before success.
3. Checked IP reputation using OSINT.
4. Verified whether VPN usage is common for this user.

## 5. MITRE ATT&CK Mapping
Tactic: Initial Access
Technique: Valid Accounts
Technique ID: T1078

## 6. False Positive Analysis

Possible legitimate explanations:
- User travelling internationally.
- User using corporate VPN exit node.
- IP geolocation database inaccuracy.

Risk indicators:
- Login time unusual (03:12 AM).
- First time seen from this country.

## 7. Escalation Decision

Escalated to Tier 2 for further investigation.

## 8. Justification

Successful authentication from a high-risk geographic location outside normal user behavior, combined with unusual login time, increases likelihood of credential compromise.

## 9. Detection Improvement Ideas

- Implement geolocation anomaly baseline detection.
- Flag impossible travel scenarios.
- Add IP reputation scoring enrichment.