# Use the Jenkinsfile for this project's CI/CD

This lesson explains how the repository's Declarative Pipeline checks the
Text-to-SQL project, builds its Docker image, and can optionally publish and
deploy that image to EC2.

The pipeline deploys the SQLite demo image, which runs `demo_sqllite.py` with
the bundled `uber.db`. It does not deploy `main.py`, connect to MySQL, or call
an AI provider. CI and image startup do not require provider keys.

## 1. What is a Jenkinsfile?

A `Jenkinsfile` is a text file containing pipeline-as-code. It is stored with
the application source, so changes to the build and deployment process can be
reviewed and versioned like other code. Jenkins reads it when it scans a
branch.

For this project it must be located at the repository root and named exactly
`Jenkinsfile` (capital `J`, no extension). If your checkout has it named
`Jenkinsfiless`, rename it to `Jenkinsfile`. For example:

```bash
# Linux or macOS
mv Jenkinsfiless Jenkinsfile
```

In PowerShell, use `Move-Item .\Jenkinsfiless .\Jenkinsfile` instead. Then
stage and push the rename:

```bash
git add -A -- Jenkinsfile Jenkinsfiless
git status
git commit -m "Add Jenkins pipeline"
git push
```

Jenkins will not discover `Jenkinsfiless` with the default script path.

## 2. Understand the pipeline flow

The project's pipeline is a Declarative Pipeline with these main parts:

- **`agent any`** — run stages on an available Jenkins node. In a separated
  setup, set the controller's built-in executors to `0` and provide an agent
  with all required tools.
- **`options`** — add timestamps to logs and prevent concurrent builds of
  this job.
- **`parameters`** — define `DEPLOY_TO_EC2`, which defaults to `false`.
- **`environment`** — define the Docker image and container names.
- **`stages`** — run CI checks first, then optionally publish and deploy.

The current stages are:

| Stage | What it does | Required tools |
| --- | --- | --- |
| Check Python syntax | Compiles the listed Python files without running the app | Python 3.12 |
| Validate SQLite database | Runs SQLite `PRAGMA integrity_check` on `uber.db`; the stage fails unless the result is `ok` | Python 3.12 and the bundled database |
| Build Docker image | Builds the root `Dockerfile` and tags the image with the Jenkins build number | Docker CLI and daemon |
| Publish Docker image | Pushes that build-number tag to Docker Hub | Docker Hub credential |
| Deploy to EC2 | Pulls the same tag on EC2 and replaces the running container | SSH key, target, and EC2 Docker access |

The publish and deploy stages both require the Multibranch job to be building
the `master` branch and `DEPLOY_TO_EC2` to be enabled. Change the branch
condition in the Jenkinsfile if your deployment branch is named `main` or
something else.

The image name currently defaults to `shahil004/text_to_sql`. Change
`IMAGE_NAME` to a Docker Hub repository you own before enabling publication.
The image tag is the Jenkins build number, for example
`yourname/text-to-sql:42`, so the deployment uses the exact image built by
that run.

## 3. Prepare the Jenkins build node

Use a Linux node with:

- Git
- Python 3.12 available as `python3.12`
- Docker CLI connected to a working Docker daemon
- OpenSSH client

The Jenkinsfile uses the Unix `sh` step, so Windows build nodes are not
configured by this pipeline. In production, run builds on a dedicated agent,
not the Jenkins controller. Docker access is effectively root-level access;
allow only trusted pipeline code to use a Docker-enabled node.

## 4. Configure Jenkins to read the Jenkinsfile

1. Make sure the correctly named root `Jenkinsfile` is committed and pushed
   to GitHub.
2. In Jenkins, select **New Item → Multibranch Pipeline**.
3. Add
   `https://github.com/shahil04/Text-to-SQL-Chatbot` as the branch source.
   Add a read-only GitHub credential if the repository is private.
4. Leave **Build Configuration → Script Path** as `Jenkinsfile`.
5. Include the branches you want checked; scan the deployment branch too.
6. Save and select **Scan Multibranch Pipeline Now**.

Jenkins creates a branch job for each discovered branch that has a Jenkinsfile.
For routine CI, push a commit to a feature branch and check its build log.

## 5. Run CI first

On the first build, Jenkins runs the syntax, SQLite, and Docker build stages.
Open the branch job's **Console Output** and confirm each stage passes.
`DEPLOY_TO_EC2` defaults to `false`, so feature-branch builds and ordinary
`master` builds do not publish or deploy.

This repository does not currently have an automated unit-test stage. These
checks do not validate AI-provider calls, MySQL connectivity, or the
application's behavior in a browser.

## 6. Add credentials only when deploying

CI-only builds need no Docker Hub or EC2 credentials. For optional deployment,
open **Manage Jenkins → Credentials** and add:

| Credential ID | Jenkins kind | Value |
| --- | --- | --- |
| `dockerhub-credentials` | Username with password | Docker Hub username and an access token allowed to push |
| `ec2-ssh-key` | SSH Username with private key | Private key for the EC2 deployment account |
| `ec2-deploy-target` | Secret text | SSH target in `username@host` form, such as `deploy@10.0.2.15` |

Keep all credentials in Jenkins, not in the Jenkinsfile, shell command, Git
repository, or Docker image. Verify the EC2 host fingerprint and add the host
key to the build agent's `~/.ssh/known_hosts`; do not turn off host-key
checking. The EC2 account must be able to run the pipeline's Docker commands
non-interactively with `sudo`. A private Docker Hub image also needs secure
pull authentication on the EC2 host.

Only allow trusted branches to use these credentials. Do not let untrusted
fork pull requests execute on an agent with deployment credentials.

## 7. Deploy a reviewed build

Before deploying, verify that:

- The build is from the intended protected branch (`master` by default).
- The Docker Hub image name is yours and the credential can push to it.
- All three Jenkins credential IDs above match exactly.
- SSH connectivity, host-key verification, and EC2 Docker access work.
- No other CI/CD system is also deploying this same container.

Then open the `master` branch job, select **Build with Parameters**, enable
`DEPLOY_TO_EC2`, and start the build. Jenkins runs CI first; only if those
stages pass does it publish and deploy the same build-number-tagged image.

On the EC2 host, verify the container:

```bash
sudo docker ps --filter name=text-to-sql-chatbot
sudo docker logs --tail 50 text-to-sql-chatbot
```

The container binds to `127.0.0.1:8501`. Do not expose port 8501 publicly;
use an authenticated HTTPS reverse proxy or other approved access layer.

## 8. Troubleshoot common failures

- **Branch has no pipeline job:** confirm the filename and path are exactly
  `Jenkinsfile` at the repository root, then rescan the Multibranch job.
- **`python3.12` is missing:** install Python 3.12 on the build node and add
  it to `PATH`.
- **Docker daemon or permission error:** check that Docker is running and
  that the trusted build agent can access it.
- **SQLite validation fails:** check that `uber.db` exists and passes
  `PRAGMA integrity_check`.
- **Publish stage is skipped:** deployment is disabled by default and only
  runs for the configured deployment branch.
- **SSH deploy fails:** check credential IDs, SSH username/key, host key,
  network access, and non-interactive Docker permission on EC2.
- **GitHub Actions also deploys:** disable one deployment workflow so two
  systems cannot replace the same container unexpectedly.

For EC2 installation layouts, see the
[one-instance learning lab](jenkins-ec2-learning-lab.md) and the
[separated production-style setup](jenkins-ec2-production.md).
