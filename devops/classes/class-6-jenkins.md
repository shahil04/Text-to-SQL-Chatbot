# Class 6: Jenkins

## Goal

Use Jenkins to check changes to this project with a pipeline running on an
Ubuntu agent.

## Apply Jenkins to this project

Follow [Apply Jenkins CI/CD to this project](jenkins_apply.md) to configure a
Multibranch Pipeline using the repository's root `Jenkinsfile`. It validates
Python syntax and the SQLite database, builds the Docker image, and documents
an opt-in Docker Hub and EC2 deployment.

## Exercise

Run the pipeline on a feature branch and confirm that CI passes without
publishing or deploying. Then, if you have a configured EC2 deployment target,
run a `master` build with `DEPLOY_TO_EC2` enabled and confirm the image is
published and the container is updated. Never hard-code credentials in the
`Jenkinsfile`.
