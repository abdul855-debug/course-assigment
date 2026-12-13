# Final Sprint Retrospective

## Individual Reflection

Throughout this capstone, I learned how Kubernetes,
OpenTofu, networking policies and deployment pipelines
work together to manage application infrastructure.

One of my biggest accomplishments was successfully
testing horizontal pod autoscaling. I was able to
increase traffic and observe the application scale
from one to four replicas.

I also tested application availability during pod
deletion and a rolling update. The application
completed the test with zero failed HTTP requests,
although some scheduled iterations were dropped.

The most challenging part was rebuilding the
infrastructure on a separate virtual machine.
PostgreSQL experienced permission issues that
required troubleshooting container security,
database initialization and AppArmor logs.

This experience helped me understand the importance
of documentation, reproducibility and troubleshooting.

In future projects, I would improve the setup
instructions, test operating system compatibility
earlier and develop a permanent security-compatible
solution for the database startup issue.
