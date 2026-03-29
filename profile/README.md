# ScholaHR

HR workflow management system for educational institutions.

## Repositories

| Repository | Actions | Issues | Commits | Pull Requests |
|:-----------|:-------:|:------:|:-------:|:-------------:|
| [scholahr-monorepo](https://github.com/ScholaHR/scholahr-monorepo) | [Actions](https://github.com/ScholaHR/scholahr-monorepo/actions) | [Issues](https://github.com/ScholaHR/scholahr-monorepo/issues) | [Commits](https://github.com/ScholaHR/scholahr-monorepo/commits/main) | [PRs](https://github.com/ScholaHR/scholahr-monorepo/pulls) |
| [terraform-infrastructure](https://github.com/ScholaHR/terraform-infrastructure) | [Actions](https://github.com/ScholaHR/terraform-infrastructure/actions) | [Issues](https://github.com/ScholaHR/terraform-infrastructure/issues) | [Commits](https://github.com/ScholaHR/terraform-infrastructure/commits/main) | [PRs](https://github.com/ScholaHR/terraform-infrastructure/pulls) |
| [supabase-backend](https://github.com/ScholaHR/supabase-backend) | [Actions](https://github.com/ScholaHR/supabase-backend/actions) | [Issues](https://github.com/ScholaHR/supabase-backend/issues) | [Commits](https://github.com/ScholaHR/supabase-backend/commits/main) | [PRs](https://github.com/ScholaHR/supabase-backend/pulls) |

## Architecture

ScholaHR is a multi-service system deployed on DigitalOcean Kubernetes:

- **scholahr-monorepo** -- Main application monorepo containing the Next.js frontend, Express backend, admin UI, admin backend, and BullMQ-based background job processing system
- **terraform-infrastructure** -- Infrastructure as Code for the Kubernetes cluster, ingress, Redis HA, KEDA autoscaling, monitoring, and CI/CD pipelines
- **supabase-backend** -- PostgreSQL database schema, migrations, Row Level Security policies, and Supabase configuration

## Tech Stack

TypeScript, Next.js 15, Express, BullMQ, Supabase (PostgreSQL + Auth), Redis, Terraform, Helm, DigitalOcean Kubernetes
