# Jenkins on EC2: separated controller, agents, and app host

This lesson deploys the project's SQLite-demo container through Jenkins with
separate EC2 roles:

```text
GitHub → Jenkins controller → Linux build agent → Docker Hub → app EC2
```

The controller schedules builds but does not execute them. The agent runs
the project's syntax check, SQLite check, and Docker build/push. The app host
pulls the tagged image and runs `demo_sqllite.py`. This separation reduces
cross-contamination, but it does not make an internet-exposed Jenkins
controller or a privileged Docker agent safe by itself.

The example assumes Ubuntu 24.04 LTS, the repository's root `Jenkinsfile`,
Docker Hub, and a deployment branch named `master`. Review the notes below
before using different regions, branches, registries, or operating systems.

**Pipeline filename:** Jenkins must find a file named exactly `Jenkinsfile`
at the repository root. If your checkout has it named `Jenkinsfiless`, rename
it to `Jenkinsfile` and push that change before configuring the job.

## 1. Plan the EC2 layout and network

Create three instances in one VPC (preferably private subnets where practical):

| Instance | Suggested starting size | Purpose |
| --- | --- | --- |
| Jenkins controller | 2 vCPU, 4 GB RAM, 50 GB storage | Jenkins UI, job scheduling, credentials |
| Build agent | 2 vCPU, 4 GB RAM, 30 GB storage | Git, Python 3.12, Docker build and push |
| App host | 2 vCPU, 2 GB RAM, 20 GB storage | Pull and run the Streamlit container |

These are starting points, not capacity guarantees. Check current AWS pricing
and your account's free-tier eligibility. Use separate EC2 key pairs or
managed access, encrypt EBS volumes, and never store private keys in the Git
repository.

Use separate security groups and least-privilege inbound rules:

| Security group | Inbound access |
| --- | --- |
| `jenkins-controller-sg` | HTTPS (443) only from the organization/VPN or an authenticated load balancer; SSH (22) only from administrator access or SSM |
| `jenkins-agent-sg` | SSH (22) from `jenkins-controller-sg` only |
| `app-host-sg` | SSH (22) from `jenkins-agent-sg` only; no public 8501 rule |

Prefer a private app-host address for `ec2-deploy-target`. Provide Jenkins UI
access through a VPN or HTTPS reverse proxy/load balancer; do not expose
Jenkins's plain HTTP port 8080 to the public internet. Keep default outbound
access only if required by your environment; the instances need access to
their package repositories, GitHub, Docker Hub, and AWS management endpoints
used by your chosen operations.

## 2. Install Jenkins on the controller

Launch Ubuntu Server 24.04 LTS, then connect with an approved administrative
method. Install Java 21 and Jenkins LTS using the
[official Jenkins Linux instructions](https://www.jenkins.io/doc/book/installing/linux/):

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre wget
java -version

sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status --no-pager jenkins
```

Finish the Jenkins setup wizard through the approved HTTPS/VPN access path.
Retrieve the one-time unlock password with:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Install the suggested plugins, create a named administrator, and configure
HTTPS before giving users access. Keep Jenkins and plugins patched, configure
backups for `JENKINS_HOME`, and enable authorization and audit logging
according to your organization's standards.

In **Manage Jenkins → Nodes**, set the built-in controller node's number of
executors to **0**. The pipeline uses `agent any`; with controller executors
disabled, it will run on available agents instead.

## 3. Prepare the build agent

Launch a separate Ubuntu 24.04 instance. Install the tools required by the
current root `Jenkinsfile` and by Jenkins' SSH agent launcher:

```bash
sudo apt update
sudo apt install -y openjdk-21-jre git python3.12 docker.io openssh-server
sudo systemctl enable --now docker ssh
java -version
python3.12 --version
docker --version
```

Create a dedicated OS account for the Jenkins agent and grant it Docker
access:

```bash
sudo adduser --disabled-password --gecos "" jenkins
sudo usermod -aG docker jenkins
```

Allow the controller to SSH to this account using a dedicated public key.
Store the matching private key in Jenkins Credentials, not on the app host or
in Git. In **Manage Jenkins → Nodes → New Node**, create a permanent agent:

1. Set a clear name such as `linux-docker-agent`.
2. Set the remote root directory to `/home/jenkins/agent`.
3. Set the number of executors to the capacity of this machine (start with
   `1` for the classroom pipeline).
4. Choose **Launch agents via SSH** and use the agent's private IP address.
5. Select the SSH credential for OS user `jenkins`; configure the verified
   host key using Jenkins's host-key verification strategy.
6. Use **Test Connection**, then save. Confirm the node is online before
   starting a build.

Install the Jenkins **SSH Build Agents** plugin if SSH launch is not
available. Use a separate SSH identity for the app deployment credential.

Docker group membership grants broad, effectively root-level host access.
Use a dedicated, patched agent; restrict which repositories and branches can
run on it; and do not schedule untrusted fork pull requests on it. For
higher-risk workloads, use isolated, ephemeral agents and a rootless or
remote-build service instead of a shared rootful Docker daemon.

## 4. Prepare the app host

Launch another Ubuntu 24.04 instance. Install and start Docker:

```bash
sudo apt update
sudo apt install -y docker.io openssh-server
sudo systemctl enable --now docker ssh
sudo docker --version
```

Create a restricted deployment account and permit the specific Docker
operations used by this pipeline. Docker access is root-equivalent, so use
this account only for trusted deployments:

```bash
sudo adduser --disabled-password --gecos "" deploy
```

Add a dedicated SSH public key to `/home/deploy/.ssh/authorized_keys`, with
ownership `deploy:deploy` and permissions `700` on `.ssh` and `600` on
`authorized_keys`. Add a sudoers rule using `visudo` so this account can run
the required Docker command non-interactively. For example, an administrator
can create `/etc/sudoers.d/text-to-sql-deploy` containing:

```text
deploy ALL=(root) NOPASSWD: /usr/bin/docker
```

Validate the file with `sudo visudo -cf /etc/sudoers.d/text-to-sql-deploy`.
Only grant this to a dedicated account on a host reserved for this
deployment; the Docker CLI can control the host as root.

From a trusted administrator workstation, create separate passphrase-protected
keys for the agent and deployment connections:

```bash
ssh-keygen -t ed25519 -f jenkins-agent -C "jenkins-agent"
ssh-keygen -t ed25519 -f jenkins-deploy -C "jenkins-deploy"
```

Install only `jenkins-agent.pub` in `/home/jenkins/.ssh/authorized_keys` on
the build agent, and only `jenkins-deploy.pub` in
`/home/deploy/.ssh/authorized_keys` on the app host. Use your approved admin
access path (for example, SSM or a bastion) to install the public keys. Keep
the private key files on the trusted workstation until you enter them
directly into Jenkins Credentials over HTTPS; set their passphrases there as
well. Never copy a private key into an EC2 user-data script or the repository.

Do not open inbound TCP 8501. The pipeline binds the container to
`127.0.0.1:8501` on the host. If users need remote app access, provide an
authenticated HTTPS reverse proxy or load balancer and review the app's
authentication requirements first.

## 5. Configure SSH access and credentials

Use separate SSH keys for:

- Controller → build agent: stored in Jenkins with ID `build-agent-ssh`.
- Build agent → app host: stored in Jenkins with ID `ec2-ssh-key`.

Install only each matching public key in the corresponding account's
`authorized_keys`. Keep private keys in Jenkins Credentials and limit who
can read or use them. Prefer short-lived access or an approved secrets/access
management system where available.

From the build agent, verify the app host's SSH fingerprint through a trusted
channel, then add the verified key to the build agent's
`~/.ssh/known_hosts`. For example, collect and inspect the key, compare its
fingerprint to the independently verified fingerprint, and only then install
it for the Jenkins agent account:

```bash
ssh-keyscan -t ed25519 <APP_HOST_PRIVATE_IP> > /tmp/app-host-known_hosts
ssh-keygen -lf /tmp/app-host-known_hosts
sudo install -d -o jenkins -g jenkins -m 700 /home/jenkins/.ssh
sudo install -o jenkins -g jenkins -m 600 /tmp/app-host-known_hosts \
  /home/jenkins/.ssh/known_hosts
rm /tmp/app-host-known_hosts
```

Do not use `StrictHostKeyChecking=no` or trust an unverified
`ssh-keyscan` result.

In **Manage Jenkins → Credentials**, create:

| Credential ID | Jenkins kind | Value |
| --- | --- | --- |
| `build-agent-ssh` | SSH Username with private key | Username `jenkins`; private key for controller-to-agent access |
| `ec2-ssh-key` | SSH Username with private key | Username `deploy`; private key for agent-to-app-host access |
| `ec2-deploy-target` | Secret text | `deploy@<APP_HOST_PRIVATE_IP>` |
| `dockerhub-credentials` | Username with password | Docker Hub username and a push-enabled access token |

Use a read-only GitHub credential only if the repository is private. Do not
reuse personal passwords or privileged administrator keys.

## 6. Install plugins and create the pipeline job

Install or verify these plugins in **Manage Jenkins → Plugins**:

- **Pipeline: Multibranch**
- **Git**
- **SSH Build Agents**
- **SSH Agent**
- **Credentials Binding**

Create the job:

1. Select **New Item → Multibranch Pipeline**.
2. Add `https://github.com/shahil04/Text-to-SQL-Chatbot` as the branch
   source. Add the read-only GitHub credential if needed.
3. Include the deployment branch. The current `Jenkinsfile` deploy stages
   require `master`; update the branch condition if your repository deploys
   from `main` or another protected branch.
4. Set **Build Configuration → Script Path** to `Jenkinsfile`.
5. Save and select **Scan Multibranch Pipeline Now**.

The current pipeline checks Python syntax and SQLite integrity, then builds
the Docker image. Publishing and deployment happen only on `master` when
`DEPLOY_TO_EC2` is enabled. No API-provider key or MySQL credentials are
needed for those CI checks.

Before deploying, update `IMAGE_NAME` near the top of the `Jenkinsfile` to a
Docker Hub repository your team owns. The checked-in value is
`shahil004/text_to_sql`. If the image is private, configure secure Docker Hub
pull authentication on the app host; do not pass registry passwords through
the command line or store them in the image.

## 7. Validate CI, then deploy

1. Push a small commit to a feature branch and confirm the syntax, SQLite,
   and Docker build stages pass.
2. Check the build's **Console Output** and verify it ran on the build agent,
   not the controller.
3. Confirm Jenkins did not publish or deploy the feature-branch build.
4. After review and merge to the protected `master` branch, open its
   Multibranch job and choose **Build with Parameters**.
5. Enable `DEPLOY_TO_EC2` and start the build.
6. Confirm the image push and SSH deployment stages pass.

On the app host, verify the deployed container:

```bash
sudo docker ps --filter name=text-to-sql-chatbot
sudo docker logs --tail 50 text-to-sql-chatbot
```

The container listens on loopback port 8501. Keep that port private.

## 8. Operate, troubleshoot, and clean up

- **Agent offline:** confirm Java is installed, controller-to-agent SSH is
  allowed by the security groups, the OS account/key are correct, and the
  fingerprint is trusted.
- **Docker permission denied on agent:** confirm the agent account belongs
  to the `docker` group and reconnect the SSH-launched agent after changing
  its group membership.
- **Pipeline runs on controller:** set its executors to zero and confirm the
  build agent is online.
- **Deployment SSH fails:** check the agent-to-app-host security-group rule,
  private IP, deployment key, verified host key, and sudoers validation.
- **Publish/deploy stages are skipped:** confirm the job is for `master` and
  `DEPLOY_TO_EC2` is enabled.
- **The app is unavailable remotely:** the service is intentionally bound to
  loopback; configure authenticated HTTPS access rather than opening 8501.

Review Jenkins access, patch the controller/agents, rotate credentials, and
remove old build workspaces and images according to a retention policy.
When the exercise is complete, terminate lab instances and clean up unused
storage and public IP resources to avoid charges.

For the simpler classroom topology, see the
[one-instance learning lab](jenkins-ec2-learning-lab.md).
