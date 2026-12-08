# Apply Jenkins CI/CD to this project

This guide wires Jenkins to the repository's existing SQLite-demo Docker
image. The pipeline checks Python syntax and the bundled `uber.db`, then
builds the image. Publishing to Docker Hub and deploying to EC2 are optional
and run only when manually enabled for the `master` branch.

The pipeline is in [`Jenkinsfile`](../../Jenkinsfile). It does not need an
AI-provider key or MySQL credentials: the Docker image runs
`demo_sqllite.py` with the bundled SQLite database.

## 1. Prepare a Jenkins build agent

Use a Linux Jenkins agent with:

- Git
- Python 3.12 (`python3.12` on `PATH`)
- Docker CLI connected to a Docker daemon
- OpenSSH client

Run pipeline builds on the agent, not the Jenkins controller (set the
controller's built-in node executors to `0`).

The agent needs network access to fetch the repository and Docker base image.
Only grant Docker access to trusted Jenkins agents; membership in the Docker
group gives broad control over that machine.

For EC2 deployment, also install the Jenkins **SSH Agent** and **Credentials
Binding** plugins. Keep the Jenkins controller and agent patched, and do not
run untrusted pull-request code on a privileged deployment agent.

## 2. Add Jenkins credentials for deployment

In Jenkins, open **Manage Jenkins → Credentials** and add these credentials
under the store/domain used by this job. The IDs must match the `Jenkinsfile`.
Do not put passwords, API keys, or private keys in source control.

| Credential ID | Jenkins kind | Value |
| --- | --- | --- |
| `dockerhub-credentials` | Username with password | Docker Hub username and an access token with permission to push the image |
| `ec2-ssh-key` | SSH Username with private key | Private key for an EC2 deployment account |
| `ec2-deploy-target` | Secret text | SSH destination in `username@host` form, such as `ubuntu@ec2.example.com` |

The EC2 account must be able to run Docker non-interactively with `sudo`.
Ensure the instance can pull the Docker Hub image. If the image repository is
private, configure Docker Hub authentication on EC2 as well.

Before deploying, add the EC2 host key to the Jenkins agent's
`~/.ssh/known_hosts`. Verify its fingerprint using a trusted source before
trusting it; the pipeline uses SSH's normal host-key checking.

## 3. Add the Jenkinsfile to the repository

The root-level `Jenkinsfile` is already configured for this project:

1. It compiles the Python application files with Python 3.12.
2. It fails if SQLite's `PRAGMA integrity_check` does not return `ok`.
3. It builds the existing Dockerfile as
   `shahil004/text_to_sql:<Jenkins build number>`.
4. It publishes and deploys that unique tag only when `DEPLOY_TO_EC2` is
   enabled on `master`.

If your Docker Hub repository differs, change `IMAGE_NAME` near the top of
the `Jenkinsfile` before pushing the commit.

The repository currently has no automated unit-test suite. These CI stages
therefore check syntax, the bundled database, and that the Docker image builds;
they do not call an AI provider or connect to MySQL.

Commit and push the root `Jenkinsfile` to the branch Jenkins will scan.

## 4. Create a Multibranch Pipeline job

1. In Jenkins, select **New Item**, enter a job name such as
   `text-to-sql-chatbot`, choose **Multibranch Pipeline**, then select **OK**.
2. Under **Branch Sources**, add the GitHub repository
   `https://github.com/shahil04/Text-to-SQL-Chatbot`.
3. Configure GitHub access if the repository is private.
4. Set branch discovery to include the branches you want checked, including
   `master`. The `branch 'master'` conditions in the Jenkinsfile assume this
   is a Multibranch Pipeline job.
5. Under **Build Configuration**, leave the script path as `Jenkinsfile`.
6. Configure a periodic branch scan (for example, every five minutes), save,
   and select **Scan Multibranch Pipeline Now**.

Jenkins should discover the repository branches containing a `Jenkinsfile`
and run the syntax, database, and Docker build stages for each branch.

## 5. Verify CI without deploying

Push a commit to a feature branch, then open its branch job in Jenkins and
review **Console Output**. Confirm that these stages pass:

- **Check Python syntax**
- **Validate SQLite database**
- **Build Docker image**

`DEPLOY_TO_EC2` defaults to `false`; feature-branch builds and normal `master`
builds do not publish or deploy.

Only allow trusted repository branches to execute on agents with deployment
credentials. Do not configure Jenkins to run untrusted fork pull requests
against this job or an agent that can access deployment credentials.

## 6. Enable a deployment from master

Before enabling this stage, confirm that all three Jenkins credentials exist,
the Docker Hub repository is correct, the EC2 host key is verified, and the
EC2 account can run Docker with `sudo`.

1. Open the `master` branch job in Jenkins and choose **Build with Parameters**.
2. Select `DEPLOY_TO_EC2`, then start the build.
3. Jenkins runs all CI stages first. If they pass, it pushes the
   build-number-tagged image and deploys that exact tag to EC2.
4. Check the build log and, over SSH, verify the container:

   ```bash
   sudo docker ps --filter name=text-to-sql-chatbot
   sudo docker logs --tail 50 text-to-sql-chatbot
   ```

The container binds to `127.0.0.1:8501` on EC2. Keep that port private and use
an authenticated HTTPS reverse proxy for remote access, as described in the
[Ubuntu deployment guide](../README.md).

## 7. Choose one deployment system

This repository already has a GitHub Actions workflow that can publish and
deploy to EC2. If you enable Jenkins deployment, disable the GitHub Actions
deployment workflow or otherwise ensure only one system deploys a given
commit. Running both can replace the same container twice and make the live
version unpredictable.

If a pipeline stage fails, open that build's **Console Output**. Syntax or
database failures must be fixed in the source; Docker failures usually
indicate an agent/daemon or image-build issue; publish/deploy failures usually
indicate missing credentials, Docker Hub permissions, SSH host verification,
or EC2 Docker access.
