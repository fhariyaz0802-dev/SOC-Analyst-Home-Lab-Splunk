# Splunk Cloud SOC Monitoring Queries

## Overview

This document contains SPL queries for failed authentication monitoring, account-level investigation, dashboard visualization, and scheduled alert development.

## 1. Failed Authentication Events

Purpose: Identify failed authentication events.

```spl
index=main
| search status=failed
```

## 2. Failed Login Attempts by Username

Purpose: Aggregate failed authentication attempts by username.

```spl
index=main
| search status=failed
| stats count by username
| sort - count
```

### Observed Results

| Username | Failed Attempts |
|---|---:|
| john | 15 |
| admin | 6 |
| Total | 21 |

Validation Status: Original tested query.

## 3. Time-Based Failed Login Monitoring

Purpose: Visualize failed authentication activity in five-minute intervals.

```spl
index=main status=failed
| timechart span=5m count AS Failed_Logins
```

Validation Status: Proposed enhancement. Requires testing.

## 4. Threshold-Based Alert Detection

Purpose: Identify accounts generating five or more failed authentication attempts within a fixed five-minute interval.

```spl
index=main status=failed
| bin _time span=5m
| stats count AS Failed_Attempts by _time username
| where Failed_Attempts >= 5
| sort - Failed_Attempts
```

Validation Status: Proposed enhancement. Requires testing.

The threshold is intended for demonstration and requires tuning before operational use.

## 5. Targeted Account Investigation

Purpose: Review failed authentication activity associated with the account generating the highest number of failures.

```spl
index=main status=failed username="john"
| table _time username status
| sort 0 _time
```

Validation Status: Proposed investigation query. Requires testing.

## 6. Scheduled Alert Configuration

| Configuration | Observed Setting |
|---|---|
| Alert Name | Multiple Failed Login Attempts |
| Status | Enabled |
| Schedule | Hourly |
| Execution Time | 15 minutes past the hour |
| Trigger Condition | Number of Results greater than 0 |
| Action | Add to Triggered Alerts |

The original screenshot confirms alert configuration but does not establish a successful alert trigger.

The proposed threshold-based query is not confirmed to be the original saved alert search.

## Detection Limitations

- Fixed time buckets may miss activity across interval boundaries.
- Detection thresholds require validation and tuning.
- Repeated authentication failures do not confirm malicious activity.
- Additional authentication and endpoint context is required.
- Enhanced queries require execution and validation.

## Related Documentation

- [Project Overview](../README.md)
- [Full Project Report](../Splunk_Cloud_SOC_Home_Lab_Report_Updated.pdf)

## Author

Fhariyazunnisa Abdul

M.S. in Management Information Systems

Auburn University at Montgomery
