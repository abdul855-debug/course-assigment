# INET 4031 Networking and Cloud Capstone

## Project Overview

This project deploys a Flask web application and
PostgreSQL database using Kubernetes, OpenTofu,
GitHub Actions and Prometheus.

## How to Run This

Follow the setup and deployment instructions in
[RUNBOOK.md](capstone/networking-cloud/RUNBOOK.md).

## Capstone Documentation

- [Architecture](capstone/networking-cloud/ARCHITECTURE.md)
- [Tool Versions](capstone/networking-cloud/TOOL-VERSIONS.txt)
- [Rebuild Gaps](capstone/networking-cloud/REBUILD-GAPS.md)
- [Final QA Report](docs/qa-report-final.md)
- [Final Retrospective](docs/final-sprint-retrospective.md)
- [Test Evidence](capstone/networking-cloud/evidence/)

## Final Results

- Web autoscaling from one to four replicas
- Zero failed HTTP requests during resilience testing
- Verified database network access restrictions
- Additional memory limits within the 768Mi budget
- Fresh VM health check returned HTTP 200
- Rebuild test completed 300 requests with zero failures

## Known Limitation

The rebuild required a temporary PostgreSQL AppArmor
workaround. See the rebuild gaps report for details.
