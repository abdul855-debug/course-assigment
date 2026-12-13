# Rebuild Gaps

## Environment

A separate Ubuntu ARM64 virtual machine was created
using VirtualBox with 4GB RAM, two CPUs and a 40GB disk.

The original VM was preserved.

## Issues Encountered

1. The main README did not contain complete rebuild
   instructions.

2. Required tools and the local application image
   had to be installed manually.

3. Database credentials had to be generated locally.

4. PostgreSQL failed to start because AppArmor denied
   process signals inside the container.

## Troubleshooting

The PostgreSQL image was changed to postgres:16-alpine
and configured to run as UID and GID 70.

Kernel logs confirmed AppArmor signal denials.

A temporary database-specific Unconfined AppArmor
profile restored database functionality.

This reduces AppArmor protection for the database
container and is not a permanent security fix.

## Final Verification

- Kubernetes node Ready
- All three application pods Running
- HPA and PDB present
- HTTP health check returned 200 OK
- 300 requests completed in a 60-second k6 test
- Zero failed HTTP requests
- P95 latency: 12.21 ms

## Remaining Work

A permanent infrastructure-as-code solution for the
AppArmor compatibility issue is still required.
The original database configuration was preserved
in the Git repository.
