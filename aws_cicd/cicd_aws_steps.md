# AWS CI/CD setup for the Text-to-SQL project

This guide wires the project into an AWS-managed pipeline:

**CodeCommit (source) → CodePipeline (orchestration) → CodeBuild (checks and
Docker build) → Amazon ECR (container image) → CodeDeploy (EC2 deployment).**

The supplied Dockerfile runs `demo_sqllite.py` with the bundled `uber.db`.
This pipeline deploys that SQLite demo; it does not deploy `main.py`, connect
to MySQL, or provide an AI-provider key. The app needs an AI-provider key in
its UI to generate SQL.

Amazon ECR is included because it stores Docker images. CodeArtifact is
optional: this project's Dockerfile installs public Python dependencies from
PyPI, so CodeArtifact is not needed for the pipeline below.

## 1. Choose an AWS region and prepare the source

Use one AWS region for CodeCommit, CodeBuild, ECR, CodeDeploy, and the EC2
instance. Ensure the AWS account has permission to create these services and
their IAM roles.

The diagram uses CodeCommit as the source. Since this repository is currently
hosted on GitHub, either push it to CodeCommit or use a GitHub connection as
the CodePipeline source instead.

### Option A: Use CodeCommit

1. In the AWS Console, open **CodeCommit** and create a repository named
   `text-to-sql-chatbot`.
2. Configure AWS CLI credentials for a principal that can push to that
   repository. Prefer an IAM Identity Center profile or other short-lived
   credentials; do not put AWS credentials in the repository.
3. Configure Git's CodeCommit credential helper:

   ```bash
   git config --global credential.helper '!aws codecommit credential-helper $@'
   git config --global credential.UseHttpPath true
   ```

4. Add CodeCommit as a remote and push the branch you want to deploy. Replace
   `<region>` with your AWS region:

   ```bash
   git remote add aws-codecommit https://git-codecommit.<region>.amazonaws.com/v1/repos/text-to-sql-chatbot
   git push aws-codecommit HEAD:main
   ```

Use `main` consistently as the pipeline source branch, or replace it with the
branch name you pushed.

### Option B: Keep GitHub as the source

In CodePipeline, choose **GitHub (via GitHub App / CodeConnections)** as the
source provider, create or select a GitHub connection, and choose this
repository and branch. The rest of the pipeline setup is the same. You can
skip creating a CodeCommit repository.

## 2. Create an ECR repository

1. Open **Amazon ECR → Private registry → Repositories**.
2. Create a private repository named `text-to-sql-chatbot` in the selected
   region.
3. Keep the repository URI handy. It looks like:
   `123456789012.dkr.ecr.us-east-1.amazonaws.com/text-to-sql-chatbot`.
4. Ensure the CodeBuild role can push to this repository and the EC2 instance
   role can pull from it. Avoid putting ECR passwords in files; the AWS CLI
   obtains short-lived ECR login tokens using IAM permissions.

## 3. Add the build and deployment files to the source

Add these files to the repository root and commit/push them to the selected
source branch. The buildspec runs syntax and SQLite checks, builds the
existing Dockerfile, pushes a commit-tagged image to ECR, and produces the
CodeDeploy bundle.

### `buildspec.yml`

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - set -eu
      - ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
      - IMAGE_TAG="$(printf '%s' "$CODEBUILD_RESOLVED_SOURCE_VERSION" | cut -c 1-12)"
      - REGISTRY="${ACCOUNT_ID}.dkr.ecr.${AWS_DEFAULT_REGION}.amazonaws.com"
      - IMAGE_URI="${REGISTRY}/${ECR_REPOSITORY_NAME}:${IMAGE_TAG}"
      - aws ecr get-login-password --region "$AWS_DEFAULT_REGION" | docker login --username AWS --password-stdin "$REGISTRY"
  build:
    commands:
      - docker run --rm -v "$CODEBUILD_SRC_DIR:/src" -w /src python:3.12-slim python -m compileall -q app main.py demo.py demo_sqllite.py sql_lite_datacreate.py
      - docker run --rm -v "$CODEBUILD_SRC_DIR:/src" -w /src python:3.12-slim python -c 'import sqlite3; c=sqlite3.connect("uber.db"); result=c.execute("PRAGMA integrity_check").fetchone()[0]; c.close(); print("Database:", result); raise SystemExit(result != "ok")'
      - docker build --pull --tag "$IMAGE_URI" .
      - docker push "$IMAGE_URI"
      - printf '%s\n' "$IMAGE_URI" > deploy/image_uri.txt

artifacts:
  base-directory: deploy
  files:
    - appspec.yml
    - image_uri.txt
    - scripts/deploy_container.sh
```

The CodeBuild environment must have Docker available and **Privileged** mode
enabled so it can build container images. The checks run in a Python 3.12
container, so the CodeBuild host does not need Python 3.12 installed.

### `deploy/appspec.yml`

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /opt/text-to-sql-chatbot
file_exists_behavior: OVERWRITE
hooks:
  AfterInstall:
    - location: scripts/deploy_container.sh
      timeout: 300
      runas: root
```

### `deploy/scripts/deploy_container.sh`

```bash
#!/bin/bash
set -euo pipefail

APP_DIR=/opt/text-to-sql-chatbot
IMAGE_URI="$(cat "$APP_DIR/image_uri.txt")"
REGION="us-east-1" # Change this to the AWS region used by the ECR repository.
REGISTRY="${IMAGE_URI%%/*}"

aws ecr get-login-password --region "$REGION" |
  docker login --username AWS --password-stdin "$REGISTRY"
docker pull "$IMAGE_URI"
docker rm -f text-to-sql-chatbot || true
docker run -d --restart=always \
  --publish 127.0.0.1:8501:8501 \
  --name text-to-sql-chatbot \
  "$IMAGE_URI"
```

Make the hook executable before committing it:

```bash
chmod +x deploy/scripts/deploy_container.sh
```

Change `REGION` to the region where the ECR repository is located. Keep the
container bound to loopback; do not expose port `8501` publicly. The instance
needs Docker Engine and AWS CLI installed, and the CodeDeploy agent must be
installed and running. Follow the
[AWS CodeDeploy agent installation instructions](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install.html)
for the instance's operating system.

## 4. Create the CodeBuild project

1. Open **CodeBuild → Build projects → Create build project**.
2. Set a project name such as `text-to-sql-chatbot-build`.
3. For **Source**, choose **CodePipeline**.
4. Select a managed Linux build image with Docker support. Set the build
   environment to **Privileged**.
5. Select the CodeBuild service role or create one. Grant it:
   - CloudWatch Logs permissions for its build log group.
   - `ecr:GetAuthorizationToken` on `*`, plus
     `ecr:BatchCheckLayerAvailability`, `ecr:CompleteLayerUpload`,
     `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, and `ecr:PutImage` on
     the `text-to-sql-chatbot` repository.
   - `sts:GetCallerIdentity`.
   - Access to the CodePipeline artifact bucket used for its input and output.
6. Under **Environment variables**, add
   `ECR_REPOSITORY_NAME=text-to-sql-chatbot`.
7. Set the buildspec to use the `buildspec.yml` file in the source.
8. Create the project.

Use least-privilege IAM policies scoped to the intended ECR repository and
artifact bucket. CodeBuild's role should be distinct from the EC2 instance
role.

## 5. Prepare the EC2 deployment target

1. Launch an Ubuntu or Amazon Linux EC2 instance in the same region. Add an
   instance tag such as `App=TextToSql` for the deployment group to select.
2. Attach an EC2 instance profile that allows the CodeDeploy agent to retrieve
   deployments from the CodePipeline artifact bucket and allows ECR image
   pulls (`ecr:GetAuthorizationToken`, `ecr:BatchGetImage`,
   `ecr:GetDownloadUrlForLayer`, and `ecr:BatchCheckLayerAvailability`).
   Restrict bucket and repository access to this pipeline's resources.
3. Install Docker Engine, AWS CLI, and the CodeDeploy agent. Ensure the
   instance can reach the AWS service endpoints and ECR.
4. In the EC2 security group, do not add a public inbound rule for port 8501.
   Provide remote access only through a secured HTTPS reverse proxy and
   authentication layer, if needed.

Also create a CodeDeploy service role for EC2/on-premises deployments, using
the permissions described in the
[CodeDeploy service role documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-service-role.html).
This service role is separate from the EC2 instance profile.

## 6. Create the CodeDeploy application and deployment group

1. Open **CodeDeploy → Applications → Create application**.
2. Name it `text-to-sql-chatbot` and select **EC2/On-premises** as the compute
   platform.
3. Create a deployment group named `text-to-sql-chatbot-ec2`.
4. Select the CodeDeploy service role created in the previous step.
5. Choose **In-place** deployment and select EC2 instances by the tag
   `App=TextToSql`.
6. Choose an appropriate deployment configuration and enable automatic
   rollback on deployment failure.

Make sure the deployment group selects only the intended EC2 instance or
instances.

## 7. Create the CodePipeline

1. Open **CodePipeline → Create pipeline** and choose a pipeline name such as
   `text-to-sql-chatbot-pipeline`.
2. Allow the wizard to create or select the pipeline service role and an S3
   artifact bucket. Keep the artifact bucket private and use the same region.
3. **Source stage:** choose CodeCommit and select the repository and branch
   from Step 1, or select the GitHub connection if using Option B. Use the
   default CodePipeline artifact format.
4. **Build stage:** choose **AWS CodeBuild**, select
   `text-to-sql-chatbot-build`, and create an output artifact such as
   `DeployBundle`.
5. **Deploy stage:** choose **AWS CodeDeploy**, select the
   `text-to-sql-chatbot` application and `text-to-sql-chatbot-ec2` deployment
   group, and use `DeployBundle` as its input artifact.
6. Review and create the pipeline.

The CodePipeline role needs access to its artifact bucket and permission to
start the selected CodeBuild project and CodeDeploy deployment group. The
wizard can create a baseline role; review and narrow its permissions for
production.

## 8. Run and verify the pipeline

1. Push a small commit to the source branch configured in CodePipeline.
2. Open the pipeline in the AWS Console and watch the Source, Build, and
   Deploy stages.
3. If Build fails, open the CodeBuild build details and inspect its
   CloudWatch log stream.
4. If Deploy fails, inspect the CodeDeploy deployment events and the
   instance's CodeDeploy agent logs.
5. On the EC2 instance, verify the container:

   ```bash
   sudo docker ps --filter name=text-to-sql-chatbot
   sudo docker logs --tail 50 text-to-sql-chatbot
   ```

The app listens on EC2 loopback port 8501. To reach it remotely, configure an
authenticated HTTPS reverse proxy; see the [Ubuntu deployment guide](../devops/README.md).

## Optional: use CodeArtifact for Python packages

CodeArtifact is a Python package repository, not a Docker image registry; ECR
stores this project's container image. The Dockerfile currently installs
dependencies from public PyPI, so skip CodeArtifact unless your organization
requires a private package repository or package proxy.

If you do use it, create a CodeArtifact domain and Python repository with a
PyPI upstream, grant the build role read access, and configure the Docker
build to authenticate with a short-lived CodeArtifact token. Do not write
tokens into the Dockerfile, build arguments, source files, or image layers.
Use Docker BuildKit secret mounts for any credentials needed during image
build.

## Security and operations notes

- Keep AWS credentials, provider API keys, and database passwords out of Git
  and Docker image layers.
- The deployed demo requires an AI-provider key entered in the Streamlit UI
  to generate SQL. Do not expose the app publicly without authentication and
  HTTPS.
- Each deploy replaces the running container and may briefly interrupt
  service. Use a load balancer and a blue/green strategy if zero-downtime
  deployment is required.
- CodeBuild validates source syntax and the bundled SQLite database and
  verifies that the image builds. It does not test AI-provider calls or a
  MySQL connection.
- If you use Jenkins or GitHub Actions to deploy the same EC2 container,
  disable one deployment path to avoid competing updates.
