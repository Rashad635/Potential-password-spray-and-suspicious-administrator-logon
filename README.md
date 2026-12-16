# Investigation Report

## Information

| Field | Details |
|---|---|
| Name | Potential password spray and suspicious administrator logon |
| Severity | High |
| Status | Escalated |
| Analyst | Mohammed Rashad Abdallah |
| Date | 29-10-2026 |

## Findings 

**Time Frame:**

- Start Time: 2026-10-29 04:11:10 UTC.
- End Time: 2026-10-29  06:12:28 UTC.

**Affected Assets**

**Hostname:**
- mts-dc.mts.local

**User Account:**
- administrator 

## Indicators of Compromise (IOCs)

**IP Addresse**
- 185[.]225[.]69[.]222

## Investigation

On 2026-10-29, multiple failed logon attempts targeting different usernames were recorded on mts-dc.mts.local, consistent with potential password-spray activity. At 06:12:28 UTC, a successful NTLM network logon using the administrator account was recorded from 185[.]225[.]69[.]222 (Budapest, Hungary). Threat intelligence reported a 100% abuse score, with 6 of 92 security vendors flagging the IP as malicious. However, this IP was not associated with the preceding failed attempts, so a direct connection between the events could not be established.

Domain-wide searches found no further malicious activity involving the administrator account or other suspicious domain activity before or after the successful logon. However, unauthorized access cannot be ruled out.

## 5 Ws and How

**WHO**

- Targeted account: administrator.
- Other usernames targeted: adm, admin, root, user, cristina, and Nicole.
- Successful logon account: administrator.
- Successful logon source: 185[.]225[.]69[.]222, associated with remote device ip172313486.

**WHAT**

 Multiple failed logon attempts against several usernames, originating from different IP addresses, with some IPs recurring.
 A subsequent successful network logon using the administrator account through NTLM from a source IP not observed in the preceding failed logon events.

**WHEN**

- Initial observed failed logon: 2026-10-29 04:11:10 UTC.
- Successful administrator logon: 2026-10-29  06:12:28 UTC.

**WHERE**

- Target device: mts-dc.mts.local.
- Failed authentication attempts: Multiple source IP addresses, with some recurring.
- Successful authentication: 185[.]225[.]69[.]222.
- Reported geolocation: Budapest, Hungary.

**WHY**

The repeated failed logons against multiple usernames may indicate password guessing or attempts to identify valid accounts. The successful administrator logon from a separately observed, suspiciously rated IP raises a separate concern about possible unauthorized access.
The available evidence does not establish whether the two activity patterns were connected or whether the successful logon was authorized.

**HOW**

The failed logon activity involved multiple source IP addresses, some of which appeared repeatedly. The subsequent successful authentication used NTLM over a network logon from 185[.]225[.]69[.]222, which was not observed among the preceding failed logon sources.

This may represent separate authentication activity. Further correlation is required to determine whether the events are related.

## Recommendations

- Validate the successful administrator logon with the system owner and determine whether the source IP and remote device are associated with approved access.

- Further examine endpoint telemetry for suspicious process execution, scheduled task creation, service installation, account changes, and lateral movement.

- If the successful logon is confirmed as unauthorized, reset the affected account's credentials, enforce account lockout or password-attempt limits, and revoke active sessions where supported.

- Assess whether the failed logon source IPs require blocking or other controls, and investigate the successful logon IP separately.

- Continue monitoring for repeated authentication failures, successful logons from suspicious sources, and additional activity involving privileged accounts.

## Conclusion

The investigation identified two authentication patterns requiring attention: repeated failed logon attempts against multiple usernames from several source IP addresses, and a successful NTLM network logon using the administrator account from a separately observed, suspiciously rated IP address.

Because the successful logon IP was not observed among the preceding failed logon sources, the available evidence does not establish that the successful authentication resulted from the observed password-guessing activity. Domain-wide searches identified no additional confirmed malicious activity, but the legitimacy of the successful administrator logon remains unverified.

## Appendix A: Technical Evidence & Screenshots

1. Failed logon
<img width="1847" height="832" alt="Initial observe" src="https://github.com/user-attachments/assets/0578af2a-5121-40c6-ba79-cd2509a06067" />

2. Successful logon
<img width="1847" height="245" alt="successfull logon" src="https://github.com/user-attachments/assets/ca6ae7da-c40e-4b10-83eb-96518fda13ba" />

## Appendix B: Threat Intelligence Findings Screenshots

<img width="1917" height="846" alt="IPinfo" src="https://github.com/user-attachments/assets/9f4fd9fd-1f46-4f78-a571-f2e56a6d972d" />
<img width="1816" height="797" alt="AbuseIPDB" src="https://github.com/user-attachments/assets/bb6e82fe-f5ba-4b7c-a3f5-4f51ce033180" />
<img width="1916" height="875" alt="VirusTotal" src="https://github.com/user-attachments/assets/34165b47-8733-43d4-ab12-bddd04059d76" />




