# Networking and Cloud Final QA Report

## Test 1: Baseline Performance
Status: Passed

- Total requests: 300
- Failure rate: 0.00%
- P95 latency: 24.93 ms
- Request rate: 4.93 requests/second

## Test 2: Autoscaling
Status: Passed

The web deployment automatically scaled from one
replica to four replicas under increased traffic.

The load test completed 7,176 HTTP requests with
zero HTTP failures at 29.89 requests/second.
There were 25 dropped iterations.

## Test 3: Application Availability
Status: HTTP failure requirement passed

A four-minute k6 test was performed while deleting
a web pod and rolling out the capstone-v2 image.

- Total HTTP requests: 7,099
- HTTP failure rate: 0.00%
- Request rate: 29.58 requests/second
- P95 latency: 874.9 ms
- Dropped iterations: 101

The HTTP failure rate remained below 1%.
The additional zero-dropped-iterations threshold
was not met.

## Test 4: NetworkPolicy
Status: Passed

The db-clients policy was tightened to require
authorized application labels. Unauthorized database
connections were denied, while authorized connections
were successful.

## Test 5: Memory Budget
Status: Passed by configured limits

- Three additional web replicas: 384Mi
- Rolling update surge replica: 128Mi
- Debug container: 64Mi
- Total additional memory limits: 576Mi
- Maximum budget: 768Mi
- Remaining budget: 192Mi

## Test 6: PodDisruptionBudget
Status: Passed

The web PDB requires at least one available replica.
At one replica, zero voluntary disruptions were allowed.
At four replicas, three disruptions were allowed.

## Test 7: Fresh VM Rebuild
Status: Functional tests passed with workaround

Rebuilt the application on a separate Ubuntu ARM64 VM.

- Kubernetes node: Ready
- Database, exporter and web: Running
- HPA and PDB: Present
- Health endpoint: HTTP 200 OK
- k6 duration: 60 seconds
- Total requests: 300
- Failed requests: 0
- Average latency: 5.58 ms
- P95 latency: 12.21 ms
- Request rate: 4.96 requests/second

An AppArmor signal permission issue prevented PostgreSQL
from starting normally. A temporary database-specific
workaround restored functionality. A permanent,
reproducible configuration fix remains outstanding.

## Evidence

Test outputs are stored in
capstone/networking-cloud/evidence/.
