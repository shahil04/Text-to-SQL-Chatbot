pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(
            name: 'DEPLOY_TO_EC2',
            defaultValue: false,
            description: 'Publish and deploy this build from master to EC2'
        )
    }

    environment {
        IMAGE_NAME = 'shahil004/text_to_sql'
        CONTAINER_NAME = 'text-to-sql-chatbot'
    }

    stages {
        stage('Check Python syntax') {
            steps {
                sh '''
                    set -eu
                    python3.12 -m compileall -q \
                      app main.py demo.py demo_sqllite.py sql_lite_datacreate.py
                '''
            }
        }

        stage('Validate SQLite database') {
            steps {
                sh '''
                    set -eu
                    python3.12 -c "import sqlite3; connection = sqlite3.connect('uber.db'); result = connection.execute('PRAGMA integrity_check').fetchone()[0]; connection.close(); print('Database:', result); raise SystemExit(result != 'ok')"
                '''
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build --pull --tag "$IMAGE_NAME:$BUILD_NUMBER" .'
            }
        }

        stage('Publish Docker image') {
            when {
                allOf {
                    branch 'master'
                    expression { params.DEPLOY_TO_EC2 }
                }
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu
                        set +x
                        printf '%s' "$DOCKERHUB_TOKEN" |
                          docker login --username "$DOCKERHUB_USERNAME" --password-stdin
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT
                        docker push "$IMAGE_NAME:$BUILD_NUMBER"
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            when {
                allOf {
                    branch 'master'
                    expression { params.DEPLOY_TO_EC2 }
                }
            }
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    withCredentials([
                        string(
                            credentialsId: 'ec2-deploy-target',
                            variable: 'DEPLOY_TARGET'
                        )
                    ]) {
                        sh '''
                            set -eu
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
