# CI/CD with GitHub Actions

This folder contains my CI/CD learning notes and practical assignments.

- **Task 1 — Terraform CI:** automatically check Terraform formatting and configuration validity.
- **Task 2 — Docker Image Publishing:** build and publish a container image to Docker Hub. Not started yet.

[Learning notes](Notes/) · [GitHub Actions](https://github.com/AbdallaHayder/DevOps-Notes/actions)

## Technologies Used

| Technology | Purpose |
|---|---|
| Git and GitHub | Version control and repository hosting |
| GitHub Actions | Run automated checks on pushes and pull requests |
| Terraform 1.17.0 | Format and validate infrastructure configuration |
| AWS provider 6.74.0 | Supply the resource definitions used during validation |
| TFLint | Check additional Terraform rules and best practices |

## Project Structure

The workflows live at the repository root. Task files, notes, and screenshots are organized under `CI-CD/`.

```text
DevOps-Notes/
├── .github/
│   └── workflows/
│       └── terraform-check.yaml
└── CI-CD/
    ├── Notes/
    ├── task-1/
    │   ├── main.tf
    │   ├── provider.tf
    │   └── .terraform.lock.hcl
    ├── screenshots/
    └── README.md
```

---

## Task 1 — Terraform Formatting and Validation

### Project Overview

I built a GitHub Actions pipeline that automatically checks Terraform formatting, configuration validity, and lint rules on pushes and pull requests.

The configuration defines a single AWS VPC. The purpose is to demonstrate automated configuration checks, rather than deploy infrastructure.

**Pipeline:**

Push or pull request → Checkout → Set up Terraform → Check formatting → Initialize providers → Validate → Install TFLint → Run TFLint

### 1. Prepare the Terraform Configuration

The configuration is stored in [`task-1/`](task-1/):

- [`main.tf`](task-1/main.tf) defines the VPC.
- [`provider.tf`](task-1/provider.tf) declares the AWS provider and region.
- [`.terraform.lock.hcl`](task-1/.terraform.lock.hcl) records provider selections and checksums.

I kept the example small so I could focus on the CI checks.

### 2. Verify the Checks Locally

From `CI-CD/task-1/`, I checked formatting:

```bash
terraform fmt -check -diff
```

- `-check` checks formatting without rewriting files.
- `-diff` displays the changes Terraform would make.
- An exit status of `0` means formatting passed.

![Local Terraform formatting check passed](screenshots/task-1-local-format-check.png)

Next, I initialized the working directory and validated the configuration:

```bash
terraform init -backend=false
terraform validate
```

Initialization installs the required provider without initializing a backend. Validation checks that the configuration is syntactically valid and internally consistent.

![Local initialization and validation passed](screenshots/task-1-local-validation.png)

### 3. Automate the Checks with GitHub Actions

The workflow is stored at:

[`.github/workflows/terraform-check.yaml`](../.github/workflows/terraform-check.yaml)

The initial workflow ran on pushes and performed these steps:

1. Checks out the repository.
2. Installs Terraform 1.17.0.
3. Runs the formatting check.
4. Initializes the AWS provider.
5. Validates the configuration.

Each Terraform command uses `CI-CD/task-1` as its working directory.

The initial run passed all checks.

![Initial Terraform CI run passed](screenshots/task-1-ci-baseline-pass.png)

[View baseline run](https://github.com/AbdallaHayder/DevOps-Notes/actions/runs/46478010359)

### 4. Test an Intentional Formatting Failure

To verify that CI catches formatting problems, I deliberately removed the space before `=`.

Original:

```hcl
cidr_block = "10.0.0.0/16"
```

Changed:

```hcl
cidr_block= "10.0.0.0/16"
```

This remained valid Terraform syntax, but it did not follow Terraform's standard formatting.

After pushing the change:

- The formatting step failed.
- The logs displayed the proposed correction.
- Provider initialization and validation were skipped.

![CI rejected the intentional formatting issue](screenshots/task-1-ci-format-fail.png)

[View intentional failure run](https://github.com/AbdallaHayder/DevOps-Notes/actions/runs/46478969722)

### 5. Fix the Formatting and Verify Recovery

I corrected the file locally using:

```bash
terraform fmt
```

Then I checked the result:

```bash
terraform fmt -check -diff
```

The check returned `0`. After committing and pushing the correction, the complete pipeline passed again.

![Terraform CI passed after the correction](screenshots/task-1-ci-format-fixed.png)

[View corrected run](https://github.com/AbdallaHayder/DevOps-Notes/actions/runs/46479873023)

The run history shows the full sequence: passing baseline, intentional failure, and successful recovery.

![Baseline, failure, and recovery workflow runs](screenshots/task-1-ci-run-history.png)

### 6. Pull Request Checks

I updated the workflow to run on both pushes and pull requests.

I opened pull request #7 from `cicd-task-1` into `main`. The Terraform checks ran automatically and passed.

![Pull request checks passed](screenshots/task-1-pr-checks-pass.png)

[View pull request #7](https://github.com/AbdallaHayder/DevOps-Notes/pull/7)

### 7. Add TFLint Checks

I added TFLint to check additional Terraform rules beyond formatting and validation.

The first run flagged a missing `required_version` declaration in `provider.tf`. Formatting and validation had passed, but TFLint identified this best-practice issue.

![TFLint detected a missing Terraform version requirement](screenshots/task-1-tflint-first-run.png)

I added `required_version = "1.17.0"` inside the configuration's `terraform` block. After committing and pushing the change, TFLint and the other checks passed.

![TFLint passed after adding the version requirement](screenshots/task-1-tflint-pass.png)

The workflow selects which Terraform version CI installs; `required_version` declares which CLI version the configuration accepts.

### Findings and Lessons Learned

| Finding | What I learned |
|---|---|
| Formatting and validation check different things | Code can be syntactically valid while failing formatting rules. |
| CI must check the intended directory | Commands need the correct working directory to inspect the task files. |
| Formatting checks should detect changes | `fmt -check` reports problems; plain `fmt` rewrites files. |
| Failed checks affect later steps | A nonzero exit status failed the formatting step and skipped subsequent checks. |
| Dependencies should be reproducible | Commit `.terraform.lock.hcl`, but ignore downloaded files under `.terraform/`. |

The formatting failure was deliberately introduced to test the pipeline, rather than an unexpected application defect.

### Scope and Limitations

- Checks run automatically on pushes and pull requests.
- No AWS resources were provisioned.
- No `terraform plan` or `terraform apply` was run for this task.
- Validation does not prove that the infrastructure will deploy successfully or behave as intended.
- TFLint checks are implemented using its built-in Terraform rules; no AWS-specific lint plugin is configured.

---

## Task 2 — Docker Image Publishing

Not started yet. Implementation steps, workflow links, screenshots, and lessons will be added as the task progresses.