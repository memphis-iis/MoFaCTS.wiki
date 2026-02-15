# MoFaCTS Implementation Cost Analysis

**Last Updated:** 2025-01-12 | **For:** Administrators & Decision Makers | **Level:** Overview

---

## Introduction

This document provides a comprehensive cost analysis for implementing the Mobile Fact and Concept Training System (MoFaCTS) educational software for a duration of one year. The software aims to enhance comprehension and retention of course material for students in community college introductory anatomy and physiology courses. The focus here is on the usage costs, specifically server and tech support costs, for three different scales: 3 classes, 10 classes, and 100 classes. Each class is assumed to have a capacity of 20 students.

## Assumptions

- **Server Costs**: We are using an AWS (Amazon Web Services) t2.medium server instance. This is a type of cloud-based server that provides a balanced amount of CPU and memory resources. The cost is based on Reserved Instance pricing, which offers a 30% cost reduction compared to On-Demand pricing.
- **Tech Support Costs**: Estimated at $50 per hour. We assume a base cost of 3 hours, with an additional hour for every 10 classes.
- **Backup Support Costs**: 30 minutes of tech support time is required for backup configuration per server. This is a one-time fixed cost for all class sizes.

## Cost Breakdown

### Server Costs with Reserved Instance

- **All Class Sizes**: $282.07/year

### Tech Support Costs

- **3 Classes**: Base 3 hours = $150/year
- **10 Classes**: Base 3 hours + 1 additional hour = $200/year
- **100 Classes**: Base 3 hours + 10 additional hours = $650/year

### Backup Support Costs

- **All Class Sizes**: $25/year

### Total Costs

- **3 Classes**: $457.07/year
- **10 Classes**: $507.07/year
- **100 Classes**: $957.07/year

### Cost Per Pupil

- **3 Classes (60 pupils)**: $7.62/pupil/year
- **10 Classes (200 pupils)**: $2.54/pupil/year
- **100 Classes (2000 pupils)**: $0.48/pupil/year

## Summary

With the revised tech support cost structure, the overall costs remain extremely cost-effective. The cost per pupil continues to decrease as the scale of implementation increases, offering substantial economies of scale. The primary cost driver remains tech support, but it has been minimized, and the server costs are relatively low due to the Reserved Instance.

## Rejoinder

Please note that the system has only been tested for 10 classes (of approximately 20 students each) with a t2.medium server. Therefore, the projections for 100 classes are speculative and should be verified with further testing.

---

## See Also

- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Beginner-friendly guide
- **[Installation Guide](Getting-Started-Installation)** - Installation options and requirements
- **[Remote Install](Remote-Install)** - Production server deployment
- **[Local Install](Local-Install)** - Local development setup
- **[Settings.json Reference](Settings-json-Reference)** - Runtime configuration reference
- **[Admin Reference](Admin-Reference)** - Administrative features
- **[Troubleshooting](Troubleshooting)** - Canonical issue triage
- **[FAQ](FAQ)** - Common questions and troubleshooting
---

**Questions?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).

