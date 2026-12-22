# ASG Hourly CPU Monitoring & Owner Alerting

A cloud cost-optimization tool that monitors **AWS Auto Scaling Groups** across all active regions and emails each ASG owner an hourly CPU usage report.

▶️ [Watch the demo](https://youtu.be/90AloMeLQe8)

## Problem
Idle compute increases cloud bills, and instances in Auto Scaling Groups are short-lived, so tracking them one by one is impractical. Instances also shouldn't be changed or deleted without the owner's permission.

## Solution
Monitor at the ASG level and send the metrics to the person who owns it, so owners can optimize their own resources.

## How It Works
1. **Discover:** scans active regions for ASGs, their capacity limits and owner tags
2. **Measure:** collects CPU metrics from CloudWatch
3. **Classify:** separates **Idle** (0% CPU) from **Empty** (no instances)
4. **Format:** builds an hourly timeline in IST
5. **Deliver:** emails an HTML dashboard to each owner through Amazon SES

## Key Features
- Multi-region ASG discovery
- Tag-based owner routing, so admins aren't flooded with alerts
- Read-and-report approach: owners decide what to change
- Easy-to-read hourly reports with no timezone conversion

## Tech Stack
AWS Auto Scaling · Amazon CloudWatch · Amazon SES
