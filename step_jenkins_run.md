# Run this project with Jenkins CI/CD

This guide uses the repository's root `Jenkinsfile` to validate the project
and build its Docker image. Publishing to Docker Hub and deploying to EC2 are
optional. The image runs the SQLite demo (`demo_sqllite.py`), not the main
`main.py` app.

The pipeline checks Python syntax, validates `uber.db`, and builds the Docker
image. It does not call an AI provider or connect to MySQL. No API key or
MySQL credentials are needed for CI.

## 1. Prepare Jenkins and a Linux build agent

Install Jenkins on a server or use an existing Jenkins instance. Follow the
[official Jenkins installation guide](https://www.jenkins.io/doc/book/installing/)
for your operating system.

The Jenkins agent that runs this pipeline must have these tools on `PATH`:

- Git
- Python 3.12, available as `python3.12`
- Docker CLI connected to a working Docker daemon
- OpenSSH client

The `Jenkinsfile` uses Unix shell steps (`sh`), so use a Linux agent. Run builds
on a dedicated agent rather than the Jenkins controller; set the controller's
built-in node executors to `0`. Restrict Docker access to trusted agents.

For EC2 deployment, install the Jenkins **Credentials Binding** and **SSH
Agent** plugins. Do not run untrusted fork pull requests on an agent with
deployment credentials.

## 2. Push the pipeline to GitHub

Ensure the repository root contains `Jenkinsfile`, then commit and push it to
GitHub. The pipeline uses the Docker image name
`shahil004/text_to_sql`; edit `IMAGE_NAME` in `Jenkinsfile` first if you use a
different Docker Hub repository.

The default `DEPLOY_TO_EC2` parameter is `false`, so normal builds only run CI
and build the image.

## 3. Create a Multibranch Pipeline job

1. In Jenkins, select **New Item**.
2. Enter a job name, select **Multibranch Pipeline**, and choose **OK**.
3. Under **Branch Sources**, add the GitHub repository:
   `https://github.com/shahil04/Text-to-SQL-Chatbot`.
   Configure repository credentials here if it is private.
4. Configure branch discovery to include the branches you want Jenkins to
   build. Include `master` if you intend to use the optional deployment stages;
   the `Jenkinsfile` gates those stages on the branch name `master`.
5. Leave **Build Configuration → Script Path** set to `Jenkinsfile`.
6. Save the job and select **Scan Multibranch Pipeline Now**.

Jenkins discovers branches containing a `Jenkinsfile` and creates a branch job
for each one. Optionally configure a GitHub webhook or a periodic scan so new
commits are discovered automatically.

## 4. Run and verify CI

1. Push a commit to a feature branch, or open the discovered branch job in
   Jenkins.
2. Select **Build Now**. On the first build, allow Jenkins to load the
   `Jenkinsfile` and create the `DEPLOY_TO_EC2` parameter.
3. Open **Console Output** and confirm these stages pass:
   - **Check Python syntax**
   - **Validate SQLite database**
   - **Build Docker image**
4. Confirm the build is successful. The image is tagged on the build agent as
   `shahil004/text_to_sql:<build-number>`.

The repository does not currently define an automated unit-test stage. These
checks verify syntax, the bundled SQLite database, and that Docker can build
the image.

To run the image temporarily on the build agent, substitute the build number
shown in Jenkins:

```bash
docker run --rm -p 8501:8501 shahil004/text_to_sql:42
```

Replace `42` with the actual build number. Open `http://localhost:8501` from
a machine that can reach that agent. The
SQLite demo needs an AI-provider key to generate SQL; enter it in the app.
Stop the container with `Ctrl+C`.

## 5. Configure credentials for optional deployment

Skip this step if you only need CI and a Docker build. In Jenkins, open
**Manage Jenkins → Credentials** and add these credentials in a store/domain
available to the Multibranch Pipeline job. Use the exact IDs below:

| Credential ID | Jenkins credential kind | Value |
| --- | --- | --- |
| `dockerhub-credentials` | Username with password | Docker Hub username and an access token with permission to push the image |
| `ec2-ssh-key` | SSH Username with private key | Private key for the EC2 deployment account |
| `ec2-deploy-target` | Secret text | SSH destination in `username@host` form, for example `ubuntu@ec2.example.com` |

Also verify that:

- The EC2 account can run Docker non-interactively with `sudo`.
- The EC2 instance can pull the image from Docker Hub. Configure Docker Hub
  authentication on EC2 if the image repository is private.
- The verified EC2 host key is in the Jenkins agent user's
  `~/.ssh/known_hosts`. Verify its fingerprint through a trusted channel
  before adding it.
- The configured Jenkins agent can SSH to EC2.

Never put credentials in the repository or hard-code them in the Jenkinsfile.

## 6. Deploy a successful `master` build to EC2 (optional)

1. Make sure the `master` branch job exists and the credentials above are
   configured.
2. Open that branch job and select **Build with Parameters**.
3. Set `DEPLOY_TO_EC2` to `true` and start the build.
4. Wait for the syntax, SQLite, and Docker build stages to pass. Jenkins then
   pushes the build-number-tagged image and deploys that same tag to EC2.
5. Check the build's **Console Output** for publish and deployment success.
6. Verify the container on EC2:

   ```bash
   sudo docker ps --filter name=text-to-sql-chatbot
   sudo docker logs --tail 50 text-to-sql-chatbot
   ```

The container publishes Streamlit only on EC2's `127.0.0.1:8501`. Keep that
port private; provide external access only through an authenticated HTTPS
reverse proxy. See the [Ubuntu deployment guide](devops/README.md) for
deployment and reverse-proxy guidance.

## Troubleshooting

- **`python3.12: not found`:** install Python 3.12 on the Linux agent and make
  sure the command is on `PATH`.
- **Docker permission or daemon error:** verify Docker is running and that the
  Jenkins agent can access its daemon.
- **Database validation fails:** restore or regenerate the demo database with
  `python3.12 sql_lite_datacreate.py`, then commit the intended database file.
- **Branch not discovered:** run **Scan Multibranch Pipeline Now** and check
  that the branch has the root `Jenkinsfile`.
- **Publish or deploy fails:** check credential IDs and permissions, Docker
  Hub access, the verified SSH host key, network connectivity, and EC2 Docker
  access.
- **Pipeline does not deploy:** deployment runs only on `master` when
  `DEPLOY_TO_EC2` is enabled. Confirm the job is for the `master` branch.

For the detailed existing Jenkins configuration notes, see
[`devops/classes/jenkins_apply.md`](devops/classes/jenkins_apply.md).
