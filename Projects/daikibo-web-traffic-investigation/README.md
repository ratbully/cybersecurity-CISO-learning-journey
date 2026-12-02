# Daikibo Industrials – Web Traffic Analysis & Suspicious Web Traffic Investigation

**Project Type:** Cybersecurity Investigation  
**Focus Area:** Web Traffic Analysis | Security Monitoring | Incident Investigation  
**Platform:** TheForge  
**Author:** Rat Bully  
**Status:** Completed Learning Simulation

---

## 1. Project Overview

This project involved investigating suspicious web traffic associated with Daikibo Industrials, a fictional industrial manufacturing organisation.

The objective was to examine web request logs, identify unusual user activity, investigate potential security concerns, and recommend measures to strengthen the organisation's security posture.

The investigation focused on identifying suspicious access patterns involving an internal manufacturing dashboard.

## 2. Investigation Objectives

The main objectives were to:

- Examine web request logs for unusual activity.
- Identify potentially suspicious user behaviour.
- Analyse request frequency and access patterns.
- Understand the potential security implications.
- Identify possible risks to internal systems and business information.
- Recommend appropriate security controls and investigation steps.

## 3. Environment & Evidence

**Primary evidence source:** `web_requests.log`

The log contained web request activity organised into blocks associated with internal IP addresses.

The investigation considered:

- User identifiers
- Internal IP addresses
- Request timestamps
- Requested dashboard resources
- Request frequency
- Access patterns

## 4. Key Investigation Findings

### Finding 1: Suspicious User Activity

The investigation identified the following user ID as suspicious:

`mdB7yD2dp1BFZPontHBQ1Z`

Requests associated with this user ID displayed an unusual pattern that required further investigation.

### Finding 2: Repeated Hourly Requests

The suspicious account generated requests at approximately hourly intervals.

The requests covered all four factory locations during each observed cycle.

This pattern was unusual because the dashboard did not have an automatic refresh feature.

### Finding 3: Missing Page Resource Requests

During the suspicious activity, the logs did not show the normal supporting page resource requests expected when a user manually loads the dashboard.

This observation, combined with the repeated timing, was consistent with automated data collection.

### Finding 4: Internal Dashboard Access

The manufacturing dashboard was described as an internal resource rather than a publicly accessible application.

This means an external attacker would likely require an internal access route, such as compromised credentials, an exposed remote access service, or an already-compromised internal device.

## 5. Security Analysis

The observed activity raises concerns about possible unauthorised account use or automated collection of internal dashboard information.

However, the available web request logs alone cannot establish:

- Whether the account credentials were stolen.
- Whether malware or an insider was involved.
- Whether information was successfully exfiltrated.
- Whether the activity was connected to any manufacturing disruption.

These possibilities require additional evidence before conclusions can be drawn.

## 6. Potential Security Risks

The findings highlight several potential risks:

- Unauthorised use of legitimate accounts.
- Automated collection of internal business information.
- Insufficient visibility into unusual account behaviour.
- Excessive account privileges.
- Potential weaknesses in internal access controls.

## 7. Security Recommendations

### Immediate Investigation

1. Preserve the original logs and relevant evidence.
2. Review the suspicious account's activity and permissions.
3. Reset credentials and revoke active sessions if unauthorised use is suspected.
4. Investigate the device and source IP associated with the activity.
5. Review VPN, authentication, and endpoint security logs.
6. Determine what information the account could access.

### Long-Term Security Improvements

1. Enforce multi-factor authentication.
2. Apply least-privilege access controls.
3. Improve monitoring of unusual request patterns.
4. Establish alerts for repetitive automated access.
5. Review internal network segmentation.
6. Maintain centralised logging and appropriate log retention.
7. Regularly review privileged and service accounts.

## 8. Lessons Learned

This investigation strengthened my understanding of:

- Web server log analysis.
- Identifying abnormal access patterns.
- Investigating suspicious user behaviour.
- Recognising potential automated activity.
- Understanding internal application security.
- Developing evidence based security recommendations.

One important lesson was that suspicious behaviour does not automatically prove a security breach. Good investigation requires evidence, context, validation, and careful conclusions.

## 9. Skills Demonstrated

- Cybersecurity investigation
- Web traffic analysis
- Log analysis
- Suspicious activity identification
- Security risk assessment
- Incident investigation
- Security recommendations
- Technical documentation

## 10. Conclusion

The investigation identified an unusual pattern of repeated access to an internal manufacturing dashboard associated with a suspicious user account.

The activity was consistent with automated data collection, but the available evidence was insufficient to establish the exact cause or confirm data exfiltration.

Further investigation of authentication records, endpoint activity, remote-access logs, and account permissions would be necessary to determine the full extent of the incident.

This project demonstrates the importance of effective monitoring, evidence-based investigation, and layered security controls in protecting organisational systems.

---

**Learning through investigation. Building technical depth. Developing security judgement.**
