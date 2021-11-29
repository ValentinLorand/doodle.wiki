# How the CI/CD workflow works

## Workflow structure
We have chosen to use a single workflow for the realization of our CI/CD (it is possible to configure different workflows, to perform different actions depending on the updated branch). In our case, the workflow is triggered if a commit is push on the master branch (it's possible to trigger it for pull requests otherwise). The field name correspons to the name of the workflow.
 
```
name: CI-CD-Master
  on:
    push:
      branches: [ master ]
```

Our workflow is divided into 3 jobs: a CI for the front, a CI for the back, and a CD. 

```
  jobs:
    CI-Front:
      ...
    CI-Back:
      ...
    CD:
      ...
```

The CD job is set up to run only if the two CIs are running correctly. 

```
  CD:
    needs: [ CI-Front, CI-Back ]
```

Each job has its own operating system and is separated into steps that are performed sequentially.
```
  CI-Front:
    runs-on: ubuntu-latest
```

## Few Tips
### Manually trigered workflow
### Environment variables
### Credentials management
### Time out
### Multiple configuration for developpment tool

# Code quality pratices

# Security concerns

# Our CI/CD

Here is our CI/CD implementation for the Doodle project:  [configuration CI](https://github.com/ValentinLorand/doodle/blob/master/.github/workflows/CI_master.yaml).