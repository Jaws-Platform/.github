[![JAWS](https://raw.githubusercontent.com/Jaws-Platform/jaws-branding/main/assets/banner/jaws-readme-banner.png)](https://github.com/Jaws-Platform/core)

# JAWS

JAWS is an AWS-native infrastructure control plane for teams that build and run software in their own AWS accounts. Platform owners define the accounts, workflows, and guardrails once. Project teams declare what they need in HCL and use the same CLI locally and in CI. As teams add projects, they can reuse the workflows and keep control of their AWS accounts, credentials, and data.

## JAWS Core

Start with [JAWS Core](https://github.com/Jaws-Platform/core), the free, open-source CLI. Core validates platform and project HCL together, previews changes before applying them, and checks each request against the project's enrollment.

- **Publish a site.** Preview adds, overwrites, and removals, then publish a reviewed build to an existing S3 origin served by CloudFront. The platform owner decides which files the project may change.
- **Request private storage.** Preview and provision a private, versioned S3 bucket within platform-defined account, naming, quota, and approval rules. The platform's storage offering retains the bucket when the project removes its declaration.

## JAWS Beacon

[JAWS Beacon](https://github.com/Jaws-Platform/beacon) is the optional controller for workflows that need to keep running after CI exits. It runs in your Tooling account and wakes the enrolled project worker when a release check is due. The planned release workflow takes one prebuilt image through approved AWS environments, waits for health checks and approvals, and pauses promotion if a gate fails.

We plan to offer paid Beacon capabilities through AWS Marketplace. The roadmap includes GitLab CI integration alongside GitHub Actions, AWS Batch integration for bounded compute jobs, and a view of release history, workload health, and AWS spend by project.[^beacon]

## Get started with Core

**V2 launch goal: under 15 minutes from Homebrew install to your first project preview**, with Homebrew, existing AWS accounts, and authorized AWS profiles ready. The guided path is designed for a platform owner setting up their first project.[^setup]

**1. Install on macOS and select V2 for this shell.**

```sh
brew install jaws-platform/tap/jaws-core
export PATH="$(brew --prefix jaws-platform/tap/jaws-core)/bin:$PATH"
hash -r
jaws --help
```

**2. Set up the platform and onboard your accounts.** Run the proposed `init` command in your platform repository.

```sh
jaws core init
```

Set the account IDs and repository URLs in `platform.hcl` using the example below. Onboard the existing accounts with a profile authorized for each account.

```sh
jaws core onboard --platform platform.hcl --account tooling --aws-profile acme-tooling
jaws core onboard --platform platform.hcl --account dev --aws-profile acme-dev
jaws core onboard --platform platform.hcl --account prod --aws-profile acme-prod
```

**3. Validate your first project and preview a change.** From a checkout with the example files below, validate both enrollments. Put the built files in `build/site/`, with `index.html` and `assets/site.css` matching the example's site binding. Then preview what publishing to an empty local target would change. The bundled demo also runs without AWS credentials. [Core quickstart](https://github.com/Jaws-Platform/core#run-a-preview)

```sh
jaws core validate --platform platform.hcl --project docs.hcl reports.hcl
mkdir -p preview-target
jaws core preview --platform platform.hcl --project docs.hcl \
  --repository https://github.com/example-org/product-docs --deployment publish \
  --artifact build --target preview-target --plan preview.json
```

## Example platform and projects

Acme uses three existing AWS accounts for tooling, development, and production. The platform owner enrolls two repositories. The docs team can publish files it owns, and the reports team can request private storage in either workload account, with approval required in production. The account IDs and URLs are fictional. [JAWS HCL contract v0.7.0](https://github.com/Jaws-Platform/contract/tree/v0.7.0)

**Platform repository · `platform.hcl`**

```hcl
contract_version = "0.7.0"
tooling_account  = "tooling"

account "tooling" {
  aws_account_id = "111111111111"
}

account "dev" {
  aws_account_id = "222222222222"
}

account "prod" {
  aws_account_id = "333333333333"
}

pipeline "public-site" {
  workload       = "site-publish"
  project_inputs = ["directory"]
}

site "product-docs" {
  url         = "https://docs.example.com/"
  owned_files = ["index.html", "assets/site.css"]
}

onboarding "docs" {
  repository  = "https://github.com/example-org/product-docs"
  deployments = { publish = { pipeline = "public-site" } }
  site        = "product-docs"
}

resource_type "private-bucket" {
  kind       = "s3-bucket"
  visibility = "private"
  on_removal = "retain"
}

onboarding "reports" {
  repository   = "https://github.com/example-org/reports"
  environments = { dev = "dev", prod = "prod" }

  resource_grants = {
    "s3-bucket" = {
      resource_types       = ["private-bucket"]
      environments         = ["dev", "prod"]
      max_per_project      = 1
      allowed_names        = ["results"]
      approval_required_in = ["prod"]
    }
  }
}
```

**Docs repository · `docs.hcl`**

```hcl
contract_version = "0.7.0"
project          = "docs"

deployment "publish" {
  inputs = { directory = "site" }
}
```

**Reports repository · `reports.hcl`**

```hcl
contract_version = "0.7.0"
project          = "reports"

resource "results" {
  uses        = "private-bucket"
  environment = "dev"
}
```

---

[JAWS V1](https://github.com/Jaws-Platform/jaws) · [Terraform modules](https://registry.terraform.io/namespaces/Jaws-Platform) · [JWall Engineering LLC](https://github.com/JWall-Engineering)

[^setup]: Homebrew is the intended first-install path. The `init` and `onboard` commands illustrate planned setup. The under-15-minute goal covers setup through the first preview and is pending end-to-end qualification. For an available source-based demo and preview commands, see the [Core guide](https://github.com/Jaws-Platform/core#develop-from-source).
[^beacon]: Beacon's controller is available for development and testing. The end-to-end release workflow, paid AWS Marketplace offering, and future integrations are planned.
