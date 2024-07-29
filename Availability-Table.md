# Availability Table

## Service Availability Metrics

| Service Name | Uptime (%) | Downtime (min) | SLA (%) | SLO (%) | Error Budget (%) | Notes |
|--------------|------------|----------------|---------|---------|------------------|-------|
| Service A    | 99.95      | 21.9           | 99.9    | 99.95   | 0.05             | Met SLO; brief maintenance window |
| Service B    | 99.85      | 65.7           | 99.9    | 99.9    | 0.10             | Missed SLO due to unexpected outage |
| Service C    | 99.99      | 4.38           | 99.9    | 99.98   | 0.01             | Exceeded SLO; high reliability |
| Service D    | 99.70      | 131.4          | 99.8    | 99.9    | 0.30             | Improvement needed; review RCA |
| Service E    | 99.90      | 43.8           | 99.9    | 99.9    | 0.10             | Met SLO; stable performance |

## Definitions

- **Service Name**: The name of the service being measured.
- **Uptime (%)**: The percentage of time the service was available.
- **Downtime (min)**: The total minutes of downtime for the measurement period.
- **SLA (%)**: The Service Level Agreement percentage, the agreed-upon availability standard.
- **SLO (%)**: The Service Level Objective percentage, the target availability set by the team.
- **Error Budget (%)**: The allowable percentage of downtime or errors as defined by the SLO.
- **Notes**: Additional notes about the service's performance, incidents, or maintenance.

## Summary

This table provides a snapshot of the availability of key services, including their error budgets. Regular review of these metrics helps ensure that we meet our SLAs and SLOs, and identify areas for improvement.

