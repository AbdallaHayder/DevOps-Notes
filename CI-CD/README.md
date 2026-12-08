# CI/CD with GitHub Actions

This folder contains my CI/CD learning notes and practical assignments.

- **Task 1 — Terraform CI:** automatically check Terraform formatting and configuration validity.
- **Task 2 — Docker Image Publishing:** build and publish a container image to Docker Hub.

[Learning notes](Notes/) · [GitHub Actions](https://github.com/AbdallaHayder/DevOps-Notes/actions)

## Technologies Used

| Technology | Purpose |
|---|---|
| Git and GitHub | Version control and repository hosting |
| GitHub Actions | Run automated checks and publish Docker images |
| Terraform 1.17.0 | Format and validate infrastructure configuration |
| AWS provider 6.74.0 | Supply the resource definitions used during validation |
| TFLint | Check additional Terraform rules and best practices |
| Docker | Build images and run application containers |
| Docker Hub | Store and distribute container images |
| Nginx | Serve the HTML webpage inside the container |
| HTML | Define the webpage’s content and structure |

## Project Structure

The workflows live at the repository root. Task files, notes, and screenshots are organized under `CI-CD/`.

```text
DevOps-Notes/
├── .github/
│   └── workflows/
│       ├── terraform-check.yaml
│       └── docker-publish.yaml
└── CI-CD/
    ├── Notes/
    ├── task-1/
    │   ├── main.tf
    │   ├── provider.tf
    │   └── .terraform.lock.hcl
    ├── task-2/
    │   ├── Dockerfile
    │   └── index.html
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

### Project Overview

I built a GitHub Actions workflow that packages a simple HTML webpage into an Nginx Docker image.

Pull requests into `main` build the image to check that it builds successfully. Relevant pushes to `main`, including merges, build and publish the image to Docker Hub.

**Pull request:**

Checkout → Build image → Skip authentication and publishing

**Push to main:**

Checkout → Build image → Log in to Docker Hub → Tag image → Push image

### 1. Prepare the HTML Page and Dockerfile

The application files are stored in [`task-2/`](task-2/):

- [`index.html`](task-2/index.html) contains the webpage.
- [`Dockerfile`](task-2/Dockerfile) packages the webpage with Nginx.

The Dockerfile contains:

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
```

`FROM` selects the Nginx base image. `COPY` places my webpage at the location Nginx uses for its default page.

### 2. Build and Test Locally

From `CI-CD/task-2/`, I built the image:

```bash
docker build -t cicd-task-2:local .
```

- `-t` assigns the image name and tag.
- `.` selects the current directory as the build context.

I started a container from that image:

```bash
docker run -d --name cicd-task-2-local -p 8080:80 cicd-task-2:local
```

- `-d` runs the container in the background.
- `--name` assigns a container name.
- `-p 8080:80` maps port `8080` on my VM to port `80` inside the container.

I opened `http://localhost:8080` in my VM’s browser and confirmed that the webpage loaded.

![Webpage running from the locally built image](screenshots/task-2-local-app.png)

After testing, I stopped and removed the test container:

```bash
docker stop cicd-task-2-local
docker rm cicd-task-2-local
```

### 3. Configure Docker Hub and GitHub Credentials

I created the public Docker Hub repository:

[`laviano95/cicd-task-2`](https://hub.docker.com/r/laviano95/cicd-task-2)

I then configured these GitHub Actions repository settings:

| Setting | Type | Purpose |
|---|---|---|
| `DOCKERHUB_USERNAME` | Variable | Stores my Docker Hub username, `laviano95` |
| `DOCKERHUB_TOKEN` | Secret | Stores a Docker Hub personal access token with Read & Write permissions |

The workflow reads these settings when authenticating. The token is not written into the workflow or committed to the repository.

### 4. Automate Building and Publishing

The workflow is stored at:

[`.github/workflows/docker-publish.yaml`](../.github/workflows/docker-publish.yaml)

It triggers on:

- Pull requests targeting `main`.
- Pushes to `main`.

For either event, changes must affect `CI-CD/task-2/**` or the Docker publishing workflow itself.

The workflow:

1. Checks out the repository.
2. Builds `cicd-task-2:check` from `CI-CD/task-2`.
3. Logs in to Docker Hub on pushes to `main`.
4. Assigns the Docker Hub image tags on pushes to `main`.
5. Pushes the tagged image on pushes to `main`.

Authentication, tagging, and publishing use this condition:

```yaml
if: github.event_name == 'push' && github.ref == 'refs/heads/main'
```

#### Verify the Pull Request Build

I opened [pull request #8](https://github.com/AbdallaHayder/DevOps-Notes/pull/8) from `cicd-task-2` into `main`.

The Docker build passed. Login, tagging, and publishing were skipped, as intended.

![Pull request build passed with publishing steps skipped](screenshots/task-2-pr-build-pass.png)

[View pull request build run](https://github.com/AbdallaHayder/DevOps-Notes/actions/runs/47629428069)

#### Verify Publishing After Merge

After merging the pull request, the push to `main` triggered the publishing workflow. Building, authentication, tagging, and pushing all passed.

![Docker image publishing workflow passed](screenshots/task-2-publish-pass.png)

[View publishing run](https://github.com/AbdallaHayder/DevOps-Notes/actions/runs/47870150364)

### 5. Verify the Published Tags

The workflow assigned two tags to the same image:

| Tag | Purpose |
|---|---|
| `latest` | Updated by this workflow to identify its most recently published image |
| Full commit SHA | Identifies the image built from that particular commit |

For this run, the commit SHA tag was:

```text
77f01282733e79d20412774a41f8a0e360e60292
```

Both tags appeared in Docker Hub.

![Latest and commit SHA tags in Docker Hub](screenshots/task-2-dockerhub-tags.png)

A commit SHA tag helps trace an image back to its source code. It is still a Docker tag and can technically be overwritten; it is not the same as an image digest.

### 6. Pull and Test the Published Image

To verify the published image, I downloaded it from Docker Hub using its commit SHA tag:

```bash
docker pull laviano95/cicd-task-2:77f01282733e79d20412774a41f8a0e360e60292
```

I checked that it appeared locally:

```bash
docker images
```

The pull output showed the same digest as the workflow’s push logs:

```text
sha256:99295e2c7766c1c2c197e12d5c494726404c7d60aedbef1631dd487a1931c8b8
```

![Published image downloaded successfully](screenshots/task-2-pull-published-image.png)

I then started a container from the downloaded image:

```bash
docker run -d --name cicd-task-2-published -p 8081:80 laviano95/cicd-task-2:77f01282733e79d20412774a41f8a0e360e60292
```

I opened `http://localhost:8081` and confirmed that the webpage loaded.

This tested the image published by GitHub Actions, rather than rebuilding it locally.

![Webpage running from the published image](screenshots/task-2-published-app.png)

After verification, I stopped and removed the container:

```bash
docker stop cicd-task-2-published
docker rm cicd-task-2-published
```

### Findings and Lessons Learned

| Finding | What I learned |
|---|---|
| Building and running are separate operations | A successful image build does not prove that the application works when started. |
| Pull requests and main pushes serve different purposes | Pull requests check the build; pushes to `main` publish the image. |
| Authentication and image naming work together | Login provides permission; `laviano95/cicd-task-2` identifies the destination repository. |
| Variables and secrets serve different purposes | The username can be a variable; the access token belongs in a secret. |
| One image can have multiple tags | `latest` and the commit SHA can point to the same image. |
| Published images should be verified | Pulling and running the published image confirmed that it served the webpage. |
| Workflows have independent triggers | My Terraform workflow also ran because it checks all pushes and pull requests without path filters. |

### Scope and Limitations

- The workflow automatically builds and publishes the image to Docker Hub.
- Pull request checks verify that the image builds; they do not run the application or perform an automated HTTP check.
- The published image was pulled and tested manually on my VM.
- The workflow does not deploy or update a running application on a remote server.
- The Dockerfile uses `nginx:latest`, so future builds may use a different Nginx base image.
- This task demonstrates automated image delivery; production deployment and monitoring are outside its scope.