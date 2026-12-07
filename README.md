<p align="center">
  <a href="https://runs-on.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
      <source media="(prefers-color-scheme: light)" srcset=".github/assets/hero-light.png">
      <img alt="RunsOn — GitHub Actions runners at AWS cost" src=".github/assets/hero-light.png" width="100%">
    </picture>
  </a>
</p>

<h1 align="center">RunsOn</h1>

<p align="center">
  <strong>Self-hosted GitHub Actions runners in your own AWS account — 4–15× cheaper than GitHub, 10-minute setup, no Kubernetes.</strong>
</p>

<p align="center">
  <a href="https://github.com/runs-on/runs-on/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/runs-on/runs-on?label=release&color=2da44e&labelColor=3b424c"></a>
  <a href="https://runs-on.com/"><img alt="5M+ jobs per day" src="https://img.shields.io/badge/scale-5M%2B%20jobs%2Fday-f0c868?labelColor=3b424c"></a>
  <a href="https://runs-on.com/#customers"><img alt="1,200+ companies" src="https://img.shields.io/badge/trusted%20by-1%2C200%2B%20companies-0969da?labelColor=3b424c"></a>
  <a href="https://runs-on.com/calculator/"><img alt="4–15× cheaper than GitHub" src="https://img.shields.io/badge/savings-4%E2%80%9315%C3%97%20cheaper-2da44e?labelColor=3b424c"></a>
  <a href="https://runs-on.com/docs/"><img alt="Documentation" src="https://img.shields.io/badge/docs-runs--on.com-24292f?labelColor=3b424c"></a>
</p>

<p align="center">
  <a href="https://runs-on.com/quickstart/"><strong>Quickstart (10 min)</strong></a> ·
  <a href="https://runs-on.com/calculator/">Cost Calculator</a> ·
  <a href="https://runs-on.com/benchmarks/">Live Benchmarks</a> ·
  <a href="https://runs-on.com/docs/flex-vs-fleet/">Flex vs Fleet</a> ·
  <a href="https://runs-on.com/pricing/">Pricing</a>
</p>

RunsOn is the self-hosted GitHub Actions control plane for AWS. It launches an isolated, ephemeral EC2 runner for every job with full GitHub Linux, Windows, ARM64, and GPU compatibility—while keeping IAM, networking, images, caches, secrets, and the AWS bill completely inside your account.

| 5M+ | 1,200+ | 4–15× | ~10 min |
| :---: | :---: | :---: | :---: |
| jobs run every day | companies in their own AWS | cheaper than GitHub-hosted | CloudFormation or Terraform setup |

<p align="center">
  <a href="https://runs-on.com/#customers">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logos-dark.png">
      <source media="(prefers-color-scheme: light)" srcset=".github/assets/logos-light.png">
      <img alt="Trusted by Tripadvisor, Apache Software Foundation, Linux Foundation, Stanford, Rancher, Airbyte, Alan, and 1,200+ teams" src=".github/assets/logos-light.png" width="100%">
    </picture>
  </a>
</p>

> *"We run **thousands of jobs per day** using it. We divided our costs by 4 while increasing the speed of our CI pipelines. **We keep everything in our own account.**"* — **Dashdoc**

## One-line migration

Keep your existing workflows, actions, and cache steps. Change `runs-on` on one job to try it:

```diff
 jobs:
   build:
-    runs-on: ubuntu-latest
+    runs-on:
+      - runs-on=${{ github.run_id }}
+      - family=m8a+c8a
+      - cpu=4
+      - extras=s3-cache
     steps:
       - uses: actions/checkout@v7
       - run: make test
```

## Real per-minute cost vs. GitHub-hosted

Published US East (`us-east-1`) EC2 spot comparisons including a 30 GB `gp3` root volume (400 MB/s):[^benchmarks]

| Runner shape | EC2 instance | RunsOn (spot) | GitHub-hosted | Savings | Single-thread CPU |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 2 vCPU Linux x64 | `m8a.large` | **$0.0007/min** | $0.0060/min | **8× cheaper** | +68% faster |
| 4 vCPU Linux x64 | `m8a.xlarge` | **$0.0013/min** | $0.0120/min | **9× cheaper** | +68% faster |
| 16 vCPU Linux x64 | `c8id.4xlarge` | **$0.0036/min** | $0.0420/min | **12× cheaper** | +44% faster |
| 64 vCPU Linux x64 | `c8i-flex.16xlarge` | **$0.0103/min** | $0.1620/min | **16× cheaper** | +44% faster |
| 4 vCPU T4 GPU | `g4dn.xlarge` | **$0.0038/min** | $0.0520/min | **14× cheaper** | NVIDIA T4 |

[^benchmarks]: Prices combine current `us-east-1` spot rates with the default 30 GB / 400 MB/s `gp3` volume ($0.0003/min). Single-thread CPU comparisons use PassMark scores (`m8a` 3,809, `c8i` 3,258 vs. GitHub x64 2,269). AWS prices change; use the [live calculator](https://runs-on.com/calculator/) and [runner benchmarks](https://runs-on.com/benchmarks/) for your region and workload.

## RunsOn vs. the alternatives

| | RunsOn (v3) | GitHub-hosted | ARC (Kubernetes) | Hosted Runner SaaS |
| :--- | :--- | :--- | :--- | :--- |
| **Where jobs run** | **Your AWS VPC** (fresh EC2 VM) | GitHub / Azure | Your EKS cluster | Vendor's cloud |
| **Compute billing** | **AWS spot/on-demand at cost** | Fixed $/min markup | Idle node pools + ops | Per-minute markup |
| **Ops burden** | **One stack, scales to zero** | None | Cluster, Helm, images, autoscaler | None (vendor trust boundary) |
| **Caching** | **Unlimited S3 + ECR in VPC** | 10 GB cap per repo | DIY | Vendor cache |
| **Security boundary** | **Zero vendor access; secrets stay in AWS** | GitHub infrastructure | Your cluster | Third-party execution plane |

[Compare RunsOn and ARC in detail →](https://runs-on.com/alternatives-to/actions-runner-controller/) · [Read the security model →](https://runs-on.com/docs/control-plane/security/)

## Two ways to run: Flex or Fleet

Use **Flex** when workflow authors should choose the runner for each job. Use **Fleet** when the platform team should publish an approved runner catalog. Both can run in the same AWS account and share one license. [Compare Flex and Fleet →](https://runs-on.com/docs/flex-vs-fleet/)

### <img src=".github/assets/mascot-flex.svg" alt="" width="28" align="absmiddle"> RunsOn Flex — describe the runner in the workflow

A Flex label selects compute, image, storage, networking, and optional capabilities per job:

```yaml
# .github/workflows/ci.yml
jobs:
  build:
    runs-on:
      - runs-on=${{ github.run_id }}
      - family=c8a+m8a
      - cpu=4
      - ram=8+16
      - image=ubuntu24-full-x64
      - extras=s3-cache
      - volume=100gb:gp3
    steps:
      - uses: actions/checkout@v7
      - run: make test
```

Other jobs can request a GPU, ARM64, Windows, a custom AMI, a static IP, or private networking in the same way. [See every Flex label →](https://runs-on.com/docs/runners/labels/)

### <img src=".github/assets/mascot-fleet.svg" alt="" width="28" align="absmiddle"> RunsOn Fleet — publish an approved catalog

The platform team defines named runner shapes and capacity limits in Terraform. Fleet pulls jobs outbound from GitHub with no inbound webhook endpoint:

```hcl
# fleet.auto.tfvars
runners = {
  linux-build = {
    cpu    = 4
    ram    = [8, 16]
    family = ["c8a", "m8a"]
    image  = "ubuntu24-full-x64"
    extras = ["s3-cache"]
  }
}

fleets = {
  linux-build = {
    timezone     = "UTC"
    runner       = "linux-build"
    runner_group = "platform"
    max_runners  = 200
  }
}
```

Workflow authors select the published fleet by name:

```yaml
# .github/workflows/ci.yml
jobs:
  build:
    runs-on: runs-on/fleet=linux-build/env=production
    steps:
      - uses: actions/checkout@v7
      - run: make test
```

Only the Terraform catalog can change a fleet's CPU, image, cache, runner group, or capacity. Fleet is in early access; pin an exact Terraform module version before rolling it out broadly. [See the Fleet installation guide →](https://runs-on.com/installation/fleet/)

## Get started

1. **Choose the operating model.** Use Flex when workflows should pick their own labels, or publish a Fleet catalog for centralized control.
2. **Deploy into your AWS account (~10 minutes).** Install [Flex with CloudFormation](https://runs-on.com/installation/flex/) or the [Terraform/OpenTofu module](https://registry.terraform.io/modules/runs-on/runs-on/aws/latest), or deploy Fleet with the [Fleet installation guide](https://runs-on.com/installation/fleet/).
3. **Connect GitHub and move one job.** Complete the private GitHub App setup (or enterprise PAT setup for Fleet), then update one job's `runs-on` label.

## Built for real CI

- **Match hardware to every workload.** Run [Linux](https://runs-on.com/docs/runners/platforms/linux/), [Windows](https://runs-on.com/docs/runners/platforms/windows/), ARM64, and [GPU](https://runs-on.com/docs/runners/platforms/gpu/) jobs in any commercial AWS region.
- **Cut compute costs without fragile jobs.** Use [spot instances with automatic on-demand fallback](https://runs-on.com/docs/costs/spot-pricing/) and an interruption circuit breaker.
- **Skip image maintenance—or bring your own.** Use public AMIs built from GitHub's full runner images (refreshed every 15 days) or [bring your own AMI](https://runs-on.com/docs/runners/custom/).
- **Reuse expensive build work.** Built-in [S3 Actions cache](https://runs-on.com/docs/performance/caching/actions/), ECR Docker pull-through cache, EFS, and EBS sticky disks.
- **Observe usage and control spend.** Export [telemetry with OpenTelemetry](https://runs-on.com/docs/observability/opentelemetry/), inspect per-job cost estimates, and enforce AWS budgets.
- **Fit your network and access model.** Private networking, multi-AZ deployment, [static IPs](https://runs-on.com/docs/runners/capabilities/static-ips/), and controlled SSH access.

## Pricing and licensing

RunsOn offers a **15-day commercial trial**, **free non-commercial use**, and a **flat annual license from €300/year ($350/year)**—never billed per minute. EC2, EBS, and S3 stay directly on your AWS bill, at cost (credits and savings plans included). [Review pricing and licensing →](https://runs-on.com/pricing/)

This public repository contains MIT-licensed CloudFormation assets and supporting files. The RunsOn server and agent are commercially licensed. See [SPONSORSHIP.md](SPONSORSHIP.md) and [current pricing](https://runs-on.com/pricing/) for source-access terms.

[Start a 15-day free trial →](https://runs-on.com/pricing/)
