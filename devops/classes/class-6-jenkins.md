# Class 6: Jenkins

## Goal

Use Jenkins to check changes to this project with a pipeline running on an
Ubuntu agent.

## Apply Jenkins to this project

Follow [Apply Jenkins CI/CD to this project](jenkins_apply.md) to configure a
Multibranch Pipeline using the repository's root `Jenkinsfile`. It validates
Python syntax and the SQLite database, builds the Docker image, and documents
an opt-in Docker Hub and EC2 deployment.

For a walkthrough of the pipeline stages, branch conditions, credentials, and
deployment flow, see
[Use the Jenkinsfile for this project's CI/CD](jenkinsfile-project-cicd.md).

For a complete EC2 walkthrough, choose the topology that fits the lesson:

- [One Ubuntu EC2 for Jenkins and the app](jenkins-ec2-learning-lab.md) —
  beginner lab only; builds run on the controller.
- [Separated Jenkins controller, agent, and app host](jenkins-ec2-production.md) —
  production-style separation with SSH and deployment credentials.

## Exercise

Run the pipeline on a feature branch and confirm that CI passes without
publishing or deploying. Then, if you have a configured EC2 deployment target,
run a `master` build with `DEPLOY_TO_EC2` enabled and confirm the image is
published and the container is updated. Never hard-code credentials in the
`Jenkinsfile`.
