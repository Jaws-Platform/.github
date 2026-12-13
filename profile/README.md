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

**2. Try a fictional owner and two projects.** Start in an empty directory with Git installed. These examples use [Contract v0.15.0](https://github.com/Jaws-Platform/contract/tree/v0.15.0/examples) and explicit paths so they work with existing Core releases supporting that version.

```sh
git clone --depth 1 --branch v0.15.0 https://github.com/Jaws-Platform/contract.git
mkdir -p owner/.jaws docs/.jaws reports/.jaws
cp contract/examples/platform/platform.hcl owner/.jaws/
cp -R contract/examples/platform/registries owner/.jaws/
cp contract/examples/projects/docs.hcl docs/.jaws/project.hcl
cp contract/examples/projects/reports.hcl reports/.jaws/project.hcl
```

In real repositories the operator supplies a separate, trusted owner checkout. The platform entry loads named registries beside it. Each project keeps one declaration in its own `.jaws/` directory. Keep an existing `jaws.hcl` basename when moving a project. Exclude configuration from published files.

**3. Validate and preview locally.** The docs project selects `site` inside the build artifact. This preview compares two files with an empty local target. It needs no AWS credentials. [Core quickstart](https://github.com/Jaws-Platform/core#run-a-preview)

```sh
jaws core validate --platform owner/.jaws/platform.hcl \
  --project docs/.jaws/project.hcl reports/.jaws/project.hcl
mkdir -p build/site/assets preview-target
echo '<h1>Docs</h1>' > build/site/index.html
echo 'body { color: navy }' > build/site/assets/site.css
jaws core preview --platform owner/.jaws/platform.hcl --project docs/.jaws/project.hcl \
  --repository https://github.com/example-org/product-docs --deployment publish \
  --artifact build --target preview-target --plan preview.json
```

## Historical example platform and projects

The following 0.7.0 example preserves the original syntax and filenames for reference. Use the versioned fixtures above with current Core.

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

[^setup]: Homebrew is the intended first-install path. The planned `init` and `onboard` commands are separate from this local example. The under-15-minute goal covers setup through the first preview and is pending end-to-end qualification. For an available source-based demo and preview commands, see the [Core guide](https://github.com/Jaws-Platform/core#develop-from-source).
[^beacon]: Beacon's controller is available for development and testing. The end-to-end release workflow, paid AWS Marketplace offering, and future integrations are planned.
