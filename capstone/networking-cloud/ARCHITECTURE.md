# Final Networking and Cloud Architecture

## Request Path

k6 on Ubuntu VM
  |
  v
Web ClusterIP Service (TCP 8080)
  |
  v
Kubernetes service routing and endpoints
  |
  v
Web Pods (TCP 5000, 1-4 replicas)
  |
  v
Database DNS and ClusterIP Service (TCP 5432)
  |
  v
db-clients NetworkPolicy
  |
  v
PostgreSQL Pod
  |
  v
Persistent Volume Claim

## Availability

The HPA scales the web deployment between one and
four replicas using a CPU utilization target of 50%.

The PDB requires at least one available web replica.

Rolling updates use maxUnavailable=0 and maxSurge=1.

## Network Security

The database NetworkPolicy permits connections from
web and db-exporter pods with db-access=allowed.

Unauthorized pods cannot connect to PostgreSQL.

## Resource Management

Each web container has a memory request of 64Mi
and a memory limit of 128Mi.

Additional planned memory limits total 576Mi,
below the 768Mi budget.

The database remains a single replica.

## Limitations

The cluster runs on a single Kubernetes node.
Node failure can interrupt the entire application.
The database is not highly available.

The rebuild VM required a temporary AppArmor
exception for PostgreSQL. This is not a permanent
security configuration.
