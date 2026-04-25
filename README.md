# DevOps Portfolio Roadmap

A documented plan for my DevOps portfolio — five projects
built in sequence, designed to connect as one system.

## The Goal
Land a remote cloud/DevOps role by building projects that
demonstrate real production thinking, not just tutorial
follow-alongs.

## The Stack
Linux · AWS · Docker · Kubernetes · Terraform · Python ·
Bash · GitHub Actions · Prometheus · Grafana

---

## The Projects

### Project 1 — Secure Linux Server
Spin up an AWS EC2 instance and harden it from scratch.
SSH key auth, UFW firewall, fail2ban, non-root sudo user,
automatic security updates. The foundation everything
else runs on.

**Status:** 🔨 In progress

---

### Project 2 — The Serverless Automator
Two Lambda functions that run in sequence every evening.
5 PM — back up Dev instance data to S3.
6 PM — shut down all running Dev instances and send a
Slack notification. Saves cloud costs automatically.

**Tools:** AWS Lambda · Python Boto3 · CloudWatch · S3 · Slack API · IAM

**Status:** 📋 Planned

---

### Project 3 — Zero-Touch Deployment Pipeline
A CI/CD pipeline that takes code from a push to a live
deployment without a single manual step. GitHub Actions
runs tests, builds a Docker image, and deploys to the
EC2 server from Project 1 via SSH.

**Tools:** GitHub Actions · Docker · AWS EC2 · Bash

**Status:** 📋 Planned

---

### Project 4 — The Container Warehouse
A fully containerized multi-service environment built
with Docker and docker-compose. Every service isolated,
networked, and orchestrated to run together. Plugged
into the Project 3 pipeline for automated deployments.

**Tools:** Docker · docker-compose · AWS EC2 · GitHub Actions

**Status:** 📋 Planned

---

### Project 5 — Self-Healing Infrastructure Platform
Infrastructure that doesn't wait for a human to fix it.
Kubernetes handles pod recreation, liveness probes catch
unhealthy containers, and HPA scales under load.
Prometheus and Grafana watch everything. Chaos tests
prove it actually works when things break.

**Tools:** Kubernetes · AWS EKS · Prometheus · Grafana ·
Helm · Docker · GitHub Actions · Python · Bash

**Status:** 📋 Planned

---

## How They Connect
These are not five separate projects.
They are one system built in layers.

- Project 3 deploys to the server from Project 1
- Project 4 runs on the infrastructure from Projects 1 and 3
- Project 5 absorbs everything — containers, pipeline,
  monitoring — and adds self-healing on top

By Project 5 the portfolio tells one story:
I can build, deploy, monitor, and recover infrastructure
without human intervention.

---

## Current Focus
Working through each project in order.
Every readme documents decisions made and lessons learned —
not just what was built, but why.

---

*Built by Abdulbasit Oladimeji — Cloud Support · Linux · DevOps*
*github.com/Abdulbasit-O*