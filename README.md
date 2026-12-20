# Splunk Cloud SOC Analyst Home Lab

## Project Overview

This hands-on cybersecurity home lab demonstrates a foundational Security Operations Center (SOC) monitoring workflow using Splunk Cloud and Search Processing Language (SPL).

The project focuses on authentication log analysis, failed login monitoring, security dashboard development, and scheduled alert configuration.

| Project Details | Description |
|---|---|
| Project Type | Cybersecurity Home Lab |
| Platform | Splunk Cloud |
| Query Language | Search Processing Language (SPL) |
| Project Date | May 5, 2026 |
| Security Focus | SIEM Monitoring, Log Analysis, Alert Configuration |
| Environment | Educational Lab |

## Tools and Technologies

- Splunk Cloud
- Search Processing Language (SPL)
- Splunk Search and Reporting
- Security Dashboard Visualization
- Scheduled Alert Configuration
- Authentication Log Analysis

## Project Objectives

- Identify failed authentication events.
- Aggregate failed login attempts by username.
- Investigate accounts generating repeated authentication failures.
- Create a centralized security monitoring dashboard.
- Configure a scheduled alert for suspicious authentication activity.
- Document investigation findings and detection limitations.

## Investigation Workflow

1. Authentication log analysis
2. SPL query execution
3. Failed login aggregation
4. Account-level investigation
5. Dashboard creation
6. Scheduled alert configuration
7. Investigation documentation

## 1. Authentication Log Analysis

The following SPL query was used to identify failed authentication events and aggregate failed login attempts by username.

```spl
index=main
| search status=failed
| stats count by username
| sort - count
```

### Query Explanation

| SPL Component | Purpose |
|---|---|
| index=main | Searches events in the main index |
| search status=failed | Filters failed authentication events |
| stats count by username | Counts failed authentication events by username |
| sort - count | Sorts results from highest to lowest |

## 2. Investigation Results

The SPL query identified 21 failed authentication events associated with two user accounts.

| Username | Failed Authentication Attempts |
|---|---:|
| john | 15 |
| admin | 6 |
| **Total** | **21** |

The account john generated the highest number of failed authentication attempts and warrants further investigation.

Repeated authentication failures alone do not confirm brute-force activity or account compromise.

The original query was executed using the All time search range.

## 3. SOC Security Monitoring Dashboard

A Splunk Cloud dashboard was created to visualize failed authentication activity.

### Dashboard Information

| Field | Description |
|---|---|
| Dashboard Name | SOC Analyst Home Lab |
| Panel Name | Failed Login Detection |
| Visualization Type | Results Table |
| Monitoring Focus | Failed Authentication Events |
| Grouping | Username |

The dashboard displays failed authentication counts for the john and admin accounts.

This visualization supports initial SOC monitoring and helps identify accounts requiring further investigation.

The original dashboard screenshot is included in the project report.

## 4. Scheduled Alert Configuration

A scheduled alert was configured in Splunk Cloud to support suspicious authentication monitoring.

### Observed Alert Settings

| Configuration Field | Observed Value |
|---|---|
| Alert Name | Multiple Failed Login Attempts |
| Alert Status | Enabled |
| Alert Type | Scheduled |
| Execution Frequency | Hourly |
| Execution Time | 15 minutes past each hour |
| Trigger Condition | Number of Results greater than 0 |
| Alert Action | Add to Triggered Alerts |

### Alert Validation Status

The original investigation evidence confirms that the scheduled alert was configured and enabled.

However, the screenshot displays no fired events for this alert.

The saved alert search, search lookback period, and minimum failed-login threshold are not visible in the available evidence.

Successful alert triggering and end-to-end alert validation remain future improvements.

## 5. SOC Analyst Assessment

| Investigation Field | Assessment |
|---|---|
| Alert Category | Suspicious Authentication |
| Total Failed Authentication Events | 21 |
| Accounts Investigated | 2 |
| Highest Failed Login Count | 15 |
| Primary Account for Review | john |
| Classification | Authentication Failures Requiring Context |
| Malicious Activity | Not Confirmed |
| Account Compromise | Not Confirmed |
| Recommended Action | Further Investigation |

The observed authentication failure counts warrant additional investigation in a production environment.

Additional authentication timestamps, source IP addresses, endpoint information, and user activity context would be required to distinguish legitimate authentication errors from potential password-guessing activity.

## 6. MITRE ATT&CK Mapping

| Category | Potential Mapping |
|---|---|
| Tactic | Credential Access |
| Tactic ID | TA0006 |
| Technique | Brute Force |
| Technique ID | T1110 |

Repeated authentication failures may be consistent with potential brute-force activity.

This mapping represents a possible investigation hypothesis rather than confirmed malicious behavior.

Reference: [MITRE ATT&CK - Brute Force](https://attack.mitre.org/techniques/T1110/)

## 7. Recommended SOC Investigation

If similar authentication activity were observed in a production environment:

1. Review the affected accounts and authentication history.
2. Investigate authentication timestamps and source IP addresses.
3. Determine whether failures occurred within a suspicious time window.
4. Check for successful authentication following repeated failures.
5. Review endpoint and identity security telemetry.
6. Validate whether the observed activity was legitimate.
7. Escalate suspicious activity when supported by additional evidence.
8. Document investigation findings and recommended response actions.

These actions are recommendations only. No production remediation or incident response was performed.

## 8. Potential False Positives

Repeated authentication failures may result from legitimate activity, including:

- Incorrect password entry.
- Expired passwords.
- Outdated stored credentials.
- Misconfigured applications or services.
- Automated authentication retries.
- Legitimate administrative activity.

Additional context is required before classifying authentication activity as malicious.

## 9. Detection Limitations

- The original SPL query aggregates failures across the selected search range.
- The original query does not include a defined time-based detection window.
- Source IP addresses and endpoint details are not included in the query output.
- The underlying log source and account privileges are not independently established.
- The saved alert search and minimum failure threshold are not available in the evidence.
- Successful alert triggering has not been demonstrated.
- The available evidence does not establish malicious intent or account compromise.

## 10. Project Documentation

The following resources document the Splunk Cloud investigation, authentication monitoring, dashboard development, scheduled alert configuration, and SPL detection queries.

| Resource | Description |
|---|---|
| [Full Project Report (PDF)](./Splunk_Cloud_SOC_Home_Lab_Report_Updated.pdf) | Investigation findings, three original evidence screenshots, dashboard visualization, and alert configuration |
| [Reusable SPL Queries](./queries/splunk-cloud-queries.md) | Authentication monitoring, account investigation, and proposed threshold-based detection queries |

## 11. Reusable SPL Detection Queries

The project includes separate SPL query documentation to support repeatable security monitoring and investigation.

| Query | Purpose | Validation Status |
|---|---|---|
| Failed Authentication Events | Identify failed authentication records | Basic search component |
| Failed Login Attempts by Username | Aggregate authentication failures by account | Original tested query |
| Time-Based Failed Login Monitoring | Visualize failed authentication activity over time | Pending Validation |
| Threshold-Based Alert Detection | Identify repeated failures within fixed five-minute intervals | Pending Validation |
| Targeted Account Investigation | Investigate failed authentication activity for a selected account | Pending Validation |

[View Complete SPL Monitoring Queries](./queries/splunk-cloud-queries.md)

The proposed detection enhancements require testing and validation before operational use.

## 12. Future Improvements

- Implement time-based authentication monitoring.
- Add configurable failed-login detection thresholds.
- Investigate source IP addresses and affected hosts.
- Correlate failed authentication with subsequent successful authentication.
- Validate enhanced SPL detection queries.
- Review the original saved alert search and lookback period.
- Validate the scheduled alert using controlled test events.
- Confirm successful alert execution through Triggered Alerts.
- Tune detection logic to reduce false positives.

## 13. Skills Demonstrated

- Security Information and Event Management (SIEM)
- Splunk Cloud
- Search Processing Language (SPL)
- Authentication Log Analysis
- Security Monitoring
- Data Aggregation
- Security Dashboard Development
- Scheduled Alert Configuration
- SOC Investigation Fundamentals
- Security Investigation Documentation

## Repository Structure

```text
SOC-Analyst-Home-Lab-Splunk/
├── README.md
├── Splunk_Cloud_SOC_Home_Lab_Report_Updated.pdf
└── queries/
    └── splunk-cloud-queries.md
```

The repository contains structured project documentation, supporting investigation evidence embedded within the PDF report, and reusable SPL monitoring queries.

## Project Outcome

This project demonstrates foundational SOC Analyst Level 1 competencies through Splunk Cloud authentication monitoring, SPL query execution, dashboard visualization, scheduled alert configuration, and investigation documentation.

### Key Results

- Analyzed 21 failed authentication events.
- Identified two accounts associated with failed authentication.
- Investigated the account with the highest failed login count.
- Created a failed login monitoring dashboard.
- Configured and enabled an hourly scheduled alert.
- Documented original investigation evidence in a professional PDF report.
- Developed supplementary SPL queries for further lab testing.
- Documented detection limitations and recommended investigation actions.

## Disclaimer

This project was conducted in a controlled cybersecurity learning environment for educational and professional portfolio development purposes.

The findings do not establish an actual organizational security breach, confirmed malicious activity, or account compromise.

Additional detection queries require validation. Successful alert triggering and production incident response were not demonstrated.

## Author

**Fhariyazunnisa Abdul**

M.S. in Management Information Systems  
Auburn University at Montgomery

Entry-Level Cybersecurity | Security Operations | Threat Detection

### Professional Links

- [Portfolio](https://fhariyaz0802-dev.github.io/portfolio-site/)
- [GitHub](https://github.com/fhariyaz0802-dev)
- [TryHackMe](https://tryhackme.com/p/fhariyazabdul)


