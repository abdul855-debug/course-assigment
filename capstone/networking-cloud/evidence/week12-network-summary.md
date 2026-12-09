# Network Traffic and Policy Testing

K6 sends HTTP requests to the web ClusterIP service
on port 8080. Kubernetes service routing through
kube-proxy directs requests to ready web pod endpoints
on port 5000.

The web application resolves the database service
through Kubernetes DNS and connects to the database
service on TCP port 5432. The service routes traffic
to the database pod endpoint.

The db-clients NetworkPolicy restricts database
connections to web and database exporter pods
with the db-access=allowed label.

Before tightening the policy, a debug pod with
only app=web could connect to the database.

After tightening the policy:
- Unauthorized debug pod: denied.
- Authorized web application: connected.
- Debug pod with authorization label: connected.

The temporary debug pod was deleted after testing.
