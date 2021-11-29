# How the CI/CD workflow works

## Structure du workflow
We have chosen to use a single workflow for the realization of our CI/CD (it is possible to configure different workflows, to perform different actions depending on the updated branch). Our workflow is divided into 3 jobs: a CI for the front, a CI for the back, and a CD. The CD job is set up to run only if the two CIs are running correctly. 

Each job is separated into steps that are performed sequentially. If one of them fails, the job fails and the CI/CD too. 

## Few Tips
### Manually trigered workflow
### Environment variables
### Credentials management
### Time out

# Code quality pratices

# Security concerns

# Our CI/CD

Here is our CI/CD implementation for the Doodle project:  [configuration CI](https://github.com/ValentinLorand/doodle/blob/master/.github/workflows/CI_master.yaml).