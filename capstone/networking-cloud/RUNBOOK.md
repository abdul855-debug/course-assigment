# Networking and Cloud Runbook

## Requirements

- Ubuntu ARM64 virtual machine
- 4GB RAM, 2 CPUs and 40GB disk
- Git, GitHub CLI, Docker, curl and jq
- k3s v1.36.5+k3s1
- OpenTofu v1.13.1
- Helm v4.3.1
- k6 v2.4.0

## Repository Setup

git clone https://github.com/abdul855-debug/course-assigment.git
cd course-assigment

## Kubernetes Configuration

mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$(id -u):$(id -g)" ~/.kube/config
chmod 600 ~/.kube/config

kubectl get nodes

## Build Application Image

sudo docker build -t week-4-web:capstone-v2 week-4/app
sudo docker save week-4-web:capstone-v2 -o /tmp/capstone-v2.tar
sudo k3s ctr images import /tmp/capstone-v2.tar

## Configure Secrets

Copy week-5/terraform.tfvars.example to
week-5/terraform.tfvars and provide local credentials.

Never commit credentials or Terraform state files.

## Initial Deployment

cd week-5
tofu init
tofu validate
tofu plan
tofu apply
cd ..

## Deployment Pipeline

Authenticate using gh auth login.

Persistent infrastructure changes must be submitted
through a pull request and pass the deployment gate.

From a clean main branch, run:

bash week-7/deploy.sh

The script checks the deployment gate, applies
OpenTofu changes and installs or updates Prometheus.
Destructive plans require manual review.

## Verification

kubectl get nodes
kubectl get pods
kubectl get hpa
kubectl get pdb
kubectl get svc

WEB_IP=$(kubectl get svc web -o jsonpath='{.spec.clusterIP}')

curl -i "http://$WEB_IP:8080/health"

## Baseline Load Test

k6 run -e BASE_URL="http://$WEB_IP:8080" capstone/networking-cloud/k6/baseline.js

## Troubleshooting

kubectl get events --sort-by=.lastTimestamp
kubectl logs deployment/db
kubectl logs deployment/web
kubectl describe hpa web-hpa
kubectl describe pdb web-pdb

For PostgreSQL startup issues, inspect AppArmor
denials in the kernel logs.

See REBUILD-GAPS.md for the observed compatibility
issue and temporary workaround.

The rebuild passed functional tests, but the
AppArmor compatibility fix is not yet automated.

## Security

Do not commit terraform.tfvars, terraform.tfstate,
state backups, passwords or secret keys.

The database is protected by a NetworkPolicy.
The cluster is single-node and is not production HA.
