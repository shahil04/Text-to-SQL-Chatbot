# Jenkins on one EC2 instance: beginner learning lab

This hands-on lab installs Jenkins and runs the project's SQLite demo on the
same Ubuntu EC2 instance. It is intentionally a small, low-cost teaching
setup, **not a production architecture**: Jenkins builds run on the controller
and Jenkins has Docker access on that host.

The pipeline checks Python syntax and `uber.db`, builds the existing Docker
image, and can optionally publish it to Docker Hub and redeploy it to this
same instance. The container runs `demo_sqllite.py`; it does not need an
AI-provider key to start, but one is needed in the app UI to generate SQL.

## What students will learn

- Launch and securely connect to an Ubuntu EC2 instance.
- Install and unlock Jenkins.
- Connect a GitHub Multibranch Pipeline to this project.
- Run CI and Docker build stages.
- Optionally publish and deploy the app image.

## Before starting

- An AWS account with permission to launch EC2 instances and edit security
  groups.
- A GitHub account and this repository.
- A Docker Hub account only if you plan to publish/deploy.
- An SSH key pair that can connect to the Ubuntu instance.

**Cost note:** EC2, EBS storage, and public IPv4 addresses can incur charges.
Use a small lab instance (for example, `t3.medium` with 30 GB storage), check
the current pricing and free-tier eligibility for your account and region,
and terminate the instance when the class is finished.

**Pipeline filename:** Jenkins looks for a file named exactly `Jenkinsfile`
in the repository root. If your local checkout has it named `Jenkinsfiless`,
rename it to `Jenkinsfile` and push that change before creating the job.

## 1. Launch the EC2 instance

1. In the AWS Console, open **EC2 → Instances → Launch instances**.
2. Name it `jenkins-learning-lab`.
3. Choose **Ubuntu Server 24.04 LTS** and an instance type suitable for your
   class. Jenkins plus Docker image builds needs more memory than a tiny
   instance; `t3.medium` is a reasonable starting point.
4. Select or create an EC2 key pair and download the private key once. Keep it
   private; do not upload it to GitHub or commit it to the project.
5. Create a security group with inbound rules:
   - **SSH (22):** source is **My IP** only.
   - **Custom TCP (8080):** source is **My IP** only, temporarily for the
     Jenkins setup wizard and classroom use.
   - Do **not** add a public inbound rule for port 8501.
6. Launch the instance. From its details, note the public IPv4 address.

Port 8080 uses plain HTTP in this lab. Do not expose it to `0.0.0.0/0`; for a
real service, put Jenkins behind HTTPS and restrict access with a VPN or
identity-aware proxy.

## 2. Connect and install Jenkins

Connect using the key pair and the Ubuntu username:

```bash
ssh -i <path-to-key.pem> ubuntu@<EC2_PUBLIC_IP>
```

Install Java 21 and the Jenkins LTS package. These commands follow Jenkins'
[official Ubuntu installation instructions](https://www.jenkins.io/doc/book/installing/linux/):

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

Open `http://<EC2_PUBLIC_IP>:8080` from the computer whose IP is allowed in
the security group. Unlock Jenkins with:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Choose **Install suggested plugins**, create the first administrator, and
install updates when prompted. Keep the password private.

## 3. Install the project's build and deployment tools

The supplied pipeline uses Linux shell steps, Python 3.12, Git, Docker, and
SSH. This lab intentionally lets the Jenkins controller run those steps.

```bash
sudo apt install -y git python3.12 docker.io openssh-server
sudo systemctl enable --now docker ssh
python3.12 --version
docker --version
```

Allow Jenkins to use Docker, then restart the services:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart docker jenkins
```

Docker access is effectively root-level access. This is acceptable only for
this isolated, trusted learning lab. Never run untrusted pull-request builds
on this instance. In production, use a separate, restricted build agent.

## 4. Install Jenkins plugins

In Jenkins, open **Manage Jenkins → Plugins → Available plugins** and install:

- **Pipeline: Multibranch**
- **Git**
- **SSH Agent**
- **Credentials Binding**

Restart Jenkins if the plugin manager requests it.

## 5. Create a Multibranch Pipeline job

1. Select **New Item**, enter `text-to-sql-chatbot`, choose
   **Multibranch Pipeline**, then select **OK**.
2. Under **Branch Sources**, add the GitHub repository:
   `https://github.com/shahil04/Text-to-SQL-Chatbot`.
3. Add a read-only GitHub credential if the repository is private.
4. Include the `master` branch if you want to use the optional deployment
   stages. The current pipeline checks for `master`; change that condition in
   the `Jenkinsfile` if your deploy branch is named differently (for example,
   `main`).
5. Leave **Build Configuration → Script Path** as `Jenkinsfile`.
6. Save, then select **Scan Multibranch Pipeline Now**.

Jenkins should discover branches that contain the root `Jenkinsfile`.

## 6. Run CI without deploying

Push a commit to a feature branch, or build a discovered branch from Jenkins.
Open that branch job's **Console Output** and check for these stages:

- **Check Python syntax**
- **Validate SQLite database**
- **Build Docker image**

The build checks source syntax, SQLite integrity, and that Docker can build the
image. It does not call an AI provider or connect to MySQL. The
`DEPLOY_TO_EC2` parameter defaults to `false`, so this step does not publish or
deploy.

## 7. (Optional) Configure deployment to this same EC2 instance

Skip this section if the goal is to teach CI only.

The pipeline connects to the instance over SSH, even though Jenkins and the
app target are on the same machine. Its target for this lab will be
`ubuntu@127.0.0.1`.

1. In Jenkins, open **Manage Jenkins → Credentials** and add:

   | ID | Kind | Value |
   | --- | --- | --- |
   | `dockerhub-credentials` | Username with password | Docker Hub username and a push-enabled access token |
   | `ec2-ssh-key` | SSH Username with private key | Username `ubuntu`; the private key whose public key is authorized for the EC2 Ubuntu account |
   | `ec2-deploy-target` | Secret text | `ubuntu@127.0.0.1` |

2. Confirm that the public key matching the Jenkins SSH credential is in
   `/home/ubuntu/.ssh/authorized_keys`. Do not paste the private key into a
   shell command or save it in the repository.
3. Verify the local SSH host fingerprint before trusting it:

   ```bash
   sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ssh-keyscan -t ed25519 127.0.0.1 > /tmp/localhost_known_hosts
   ssh-keygen -lf /tmp/localhost_known_hosts
   ```

   Compare the fingerprints. Only if they match, add the key to the Jenkins
   service account's `known_hosts`:

   ```bash
   sudo install -d -o jenkins -g jenkins -m 700 /var/lib/jenkins/.ssh
   sudo install -o jenkins -g jenkins -m 600 /tmp/localhost_known_hosts \
     /var/lib/jenkins/.ssh/known_hosts
   rm /tmp/localhost_known_hosts
   ```

   Do not disable SSH host-key checking.
4. Ensure the Docker Hub image name in the root `Jenkinsfile` is a repository
   you own and can push to. The current value is
   `shahil004/text_to_sql`. If you change it, make the same repository
   available to the deployment host. A public image is simplest for this lab;
   a private image also needs secure Docker Hub pull authentication for the
   root account because the pipeline runs `sudo docker pull`.
5. Open the `master` branch job and select **Build with Parameters**. Enable
   `DEPLOY_TO_EC2` and start the build.

The deployment uses `sudo docker` on the Ubuntu host. The Ubuntu account must
be able to run Docker non-interactively. The image binds to
`127.0.0.1:8501`; do not open port 8501 to the internet.

Verify the container on EC2:

```bash
sudo docker ps --filter name=text-to-sql-chatbot
sudo docker logs --tail 50 text-to-sql-chatbot
```

To view the app privately from your computer, open an SSH tunnel in a local
terminal:

```bash
ssh -i <path-to-key.pem> -L 8501:127.0.0.1:8501 ubuntu@<EC2_PUBLIC_IP>
```

Then browse to `http://localhost:8501`. Enter an AI-provider key in the app
only if you want to generate SQL.

## 8. Troubleshoot and clean up

- **Jenkins page does not load:** confirm Jenkins is active and that TCP 8080
  is allowed from your current public IP.
- **Branch is not found:** run **Scan Multibranch Pipeline Now** and check
  the exact root filename is `Jenkinsfile`.
- **`python3.12` not found:** confirm Ubuntu 24.04 is running and install
  Python 3.12 on the instance.
- **Docker permission denied:** verify `jenkins` is in the `docker` group
  and restart Jenkins after changing group membership.
- **Publish/deploy stage is skipped:** it runs only for `master` when
  `DEPLOY_TO_EC2` is enabled.
- **SSH deployment fails:** verify credential IDs, the authorized public
  key, the host key entry, and non-interactive Docker access.

When the class is over, stop or terminate the EC2 instance and remove any
unused EBS volumes, snapshots, Elastic IPs, or other resources you created.
Stopping an instance may not stop all storage or address charges.

## Instructor discussion

Ask students why this is not a production design: Jenkins and the application
share one failure domain, controller builds have excessive privileges, and
the Jenkins UI has no HTTPS reverse proxy. Next, compare with the
[separated production-style lesson](jenkins-ec2-production.md).
