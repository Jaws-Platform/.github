[![Jaws: one platform for building and running software in the cloud](https://raw.githubusercontent.com/Jaws-Platform/jaws-branding/main/assets/banner/jaws-readme-banner.png)](https://github.com/Jaws-Platform/jaws)

**Jaws is one tool for creating and managing cloud infrastructure across
providers**, so teams can build software in the cloud securely, safely and
reliably. Cost governance, monitoring, security and opinionated defaults are
built in from the ground up, not bolted on later.

Jaws supports **AWS** and **Databricks** today, with **GCP** and **Azure** on
the way. It is configurable enough for an enterprise with its own standards,
and opinionated enough that a small business can stand up a secure, governed
platform without building one.

### What comes built in

- **Cost governance across clouds.** Every resource is tagged and allocated
  to a project, and bills from every source are normalized to the FinOps
  FOCUS schema, so cost is visible and governed from the first deploy.
- **Monitoring.** Self-hosted Grafana with cost and host dashboards and
  alerts, provisioned with the platform rather than added afterwards.
- **Security and guardrails.** Least-privilege CI roles over OIDC with no
  long-lived keys, account guardrails, private state and consistent naming.
- **Accounts and identity.** Cloud accounts, their contacts and usage, and
  IAM Identity Center access, managed from configuration.
- **Organizational email.** Domains, mailboxes and aliases on Zoho Mail, with
  the DNS records that go with them.
- **Workloads ready to go.** Static and private sites with preview
  environments, Databricks workspaces with Unity Catalog, research workloads
  with remote tasks and datasets, and long-running services.
- **Engineering automation.** Plans and previews posted on every pull
  request, reusable CI workflows and releases cut automatically.

### How it fits together

**The control plane: [`jaws`](https://github.com/Jaws-Platform/jaws).** The
`jaws` CLI and its workflows create and manage a platform's infrastructure
from configuration. A platform keeps its configuration in a hub repository,
and each project declares what it needs in one `jaws.yaml`. Jaws derives the
rest: accounts, regions, networking, names, state and roles. Project
repositories keep no Terraform.

**The building blocks: [Terraform modules on the public
registry](https://registry.terraform.io/namespaces/Jaws-Platform).** Jaws
owns a family of Terraform modules (foundation, network, CI, sites,
monitoring, Databricks and more) that the control plane composes. They are
plain Terraform with no dependency on Jaws: everything is an input, so
infrastructure and platform engineers can drop them into any stack as
plug-and-play building blocks. AWS modules are published today; GCP and Azure
families will follow.

### Where it is going

- **More clouds.** Terraform module families for GCP and Azure, managed by
  the same control plane with the same cost governance and monitoring.
- **Deployment orchestration.** Jaws will own deployments as well as
  infrastructure, promoting a service through dev, stage and prod, or
  whatever environments a team configures.
- **Agentic engineering.** Agents that teams can spin up on their platform to
  help them develop, operate and ship their products.

---

Jaws is a product of [JWall Engineering LLC](https://github.com/JWall-Engineering),
© 2026. Everything is MIT licensed.
