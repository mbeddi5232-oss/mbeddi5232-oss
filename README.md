# Mohammed Amine BEDDI

**Looking for a 2027 DevOps or Infrastructure PFE internship in Casablanca or remote.**

I'm a final-year Telecommunications and Networks engineering student at ENSA Safi, Morocco. I use a small FastAPI service to practice releasing software, operating it on Linux and diagnosing failures.

## From release to recovery

| Project | What I tested | Evidence |
| --- | --- | --- |
| [**DeployFlow**](https://github.com/mbeddi5232-oss/deployflow-cicd) | GitHub Actions tests the code, scans the Docker image with Trivy and publishes it to GHCR. During a local release drill, a failed smoke test triggered rollback. | [Pipeline](https://github.com/mbeddi5232-oss/deployflow-cicd/actions/runs/51418063745) · [Rollback drill](https://github.com/mbeddi5232-oss/deployflow-cicd/blob/main/docs/progress.md#ubuntu-release-drill) |
| [**DeployFlow Infrastructure**](https://github.com/mbeddi5232-oss/deployflow-infrastructure) | Ansible configures NGINX over SSH. A second run makes zero changes. Only the proxy publishes a port, bound to localhost. | [Gateway checks](https://github.com/mbeddi5232-oss/deployflow-infrastructure/actions/runs/51421442838) · [Playbook](https://github.com/mbeddi5232-oss/deployflow-infrastructure/blob/main/ansible/site.yml) |
| [**OpsGuard**](https://github.com/mbeddi5232-oss/opsguard-monitoring) | I tested two failures separately. In one the API stopped. In the other Prometheus lost metrics while the API still returned HTTP 200. Both alerts reached Alertmanager and cleared after recovery. | [Runbook](https://github.com/mbeddi5232-oss/opsguard-monitoring/blob/main/docs/deployflow.md) · [Incident record](https://github.com/mbeddi5232-oss/opsguard-monitoring/blob/main/docs/progress.md#automated-metrics-failure-23-december-2026) |

**Try the infrastructure lab** with Docker and Python 3.10+ on an x86-64 machine running Linux containers.

```sh
git clone https://github.com/mbeddi5232-oss/deployflow-infrastructure.git
cd deployflow-infrastructure
python verify.py --start
docker compose down
```

The test checks the network boundary and a full task lifecycle through NGINX. The [separate Terraform exercise](https://github.com/mbeddi5232-oss/deployflow-infrastructure/tree/main/terraform) covers VPC addressing, subnet configuration and route tables using a mocked AWS provider. I'm learning cloud networking and IAM. These labs run locally.
