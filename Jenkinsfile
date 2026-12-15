pipeline {
    // Run this pipeline on any Jenkins agent that has Git, Python, Docker,
    // and SSH access so the build can be executed by the available infrastructure.
    agent any

    options {
        // Add timestamps to logs and prevent overlapping builds that could
        // overwrite the same Jenkins build number or conflict on Docker and EC2.
        timestamps()
        disableConcurrentBuilds()
    }

    parameters {
        // Publishing and deployment are opt-in to prevent an accidental push
        // or deployment from a normal CI build.
        booleanParam(
            name: 'DEPLOY_TO_EC2',
            defaultValue: false,
            description: 'Publish and deploy this build from master to EC2'
        )
    }

    environment {
        // Reuse these values across build, push, and deployment stages.
        IMAGE_NAME = 'shahil004/text_to_sql'
        CONTAINER_NAME = 'text-to-sql-chatbot'
    }

    stages {
        stage('Check Python syntax') {
            steps {
                sh '''
                    set -eu
                    # Catch Python syntax or import-independent compilation errors
                    # before building the Docker image.
                    python3.12 -m compileall -q \
                      app main.py demo.py demo_sqllite.py sql_lite_datacreate.py
                '''
            }
        }

        stage('Validate SQLite database') {
            steps {
                sh '''
                    set -eu
                    # Verify that uber.db is readable and structurally healthy
                    # before packaging it into the application image.
                    python3.12 -c "import sqlite3; connection = sqlite3.connect('uber.db'); result = connection.execute('PRAGMA integrity_check').fetchone()[0]; connection.close(); print('Database:', result); raise SystemExit(result != 'ok')"
                '''
            }
        }

        stage('Build Docker image') {
            steps {
                // --pull uses the newest base image and the build number uniquely
                // identifies the image produced by this Jenkins run.
                sh 'docker build --pull --tag "$IMAGE_NAME:$BUILD_NUMBER" .'
            }
        }

        stage('Publish Docker image') {
            when {
                // Require both master branch and explicit opt-in so only approved
                // master builds are published.
                allOf {
                    branch 'master'
                    expression { params.DEPLOY_TO_EC2 }
                }
            }
            steps {
                withCredentials([
                    // Keep Docker credentials out of the Jenkinsfile and shell logs.
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu
                        set +x
                        # Pipe the token to Docker instead of placing it in command arguments.
                        printf '%s' "$DOCKERHUB_TOKEN" |
                          docker login --username "$DOCKERHUB_USERNAME" --password-stdin
                        # Always attempt logout, even if the push step fails.
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT
                        docker push "$IMAGE_NAME:$BUILD_NUMBER"
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            when {
                // Run this environment-changing stage only for an explicit
                // deployment request from the master branch.
                allOf {
                    branch 'master'
                    expression { params.DEPLOY_TO_EC2 }
                }
            }
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    withCredentials([
                        // Store the EC2 SSH destination separately as a Jenkins secret.
                        string(
                            credentialsId: 'ec2-deploy-target',
                            variable: 'DEPLOY_TARGET'
                        )
                    ]) {
                        sh '''
                            set -eu
                            # BatchMode prevents SSH prompts, which keeps deployment
                            # unattended and fails clearly if authentication is unavailable.
                            # The remote command replaces the current container and maps
                            # port 8501 only to EC2 localhost for controlled exposure.
                            ssh -o BatchMode=yes "$DEPLOY_TARGET" \
                              "sudo docker pull '$IMAGE_NAME:$BUILD_NUMBER' && \
                              (sudo docker rm -f '$CONTAINER_NAME' || true) && \
                              sudo docker run -d --restart=always \
                                -p 127.0.0.1:8501:8501 \
                                --name '$CONTAINER_NAME' \
                                '$IMAGE_NAME:$BUILD_NUMBER'"
                        '''
                    }
                }
            }
        }
    }
}
