# How the CI workflow works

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
    CI-Docker:
      ...
```

The *CI-Docker* job is set up to run only if the two CIs are running correctly. 

```
  CI-Docker:
    needs: [ CI-Front, CI-Back ]
```

Each job has its own operating system and is separated into steps that are performed sequentially.
```
  CI-Front:
    runs-on: ubuntu-latest
    steps:
      - name:
        ...
      - name: 
        ...
```

Each step corresponds to the execution of a command in the working environment, or to the call of a github action. You can add parameters usingthe keyword *with*. Here are some examples :
```
      - name: Setup Java 11
        uses: actions/setup-java@v2
        with:
          distribution: 'zulu'
          java-version: '11'

        ...

      - name: Install Dependencies
        run: npm install
```

Workflows work in cascade, meaning if a step fails, the associated job fails and the worflow too.

## Few Tips
### Manually trigered workflow
You can add *workflow-dispatch:* at the beginning of the worklow configuration in the .yaml file in order to allow manual triggers on jobs.

### Environment variables
It is possible to define environment variables for each jobs and use it in steps. This example allows you to define the path to the working directory :
```
jobs:
  (...)
  CI-Front:
    runs-on: ubuntu-latest
    env:
      working-directory: ./front

    steps:
      (...)
      - name: My Step name
        working-directory: ${{env.working-directory}}
        run: *myCommand*
```
### Credentials management
Although we have chosen not to keep this element, it is possible to define secrets in the repository. These secrets store identifiers for github for example. Here, the semantic release action executed its changes as one of us. (To know more about secrets : [Github Secrets](https://github.com/ValentinLorand/doodle/wiki/Secrets)).
```
      - name: Action For Semantic Release
        uses: cycjimmy/semantic-release-action@v2.6.0
        env:
          GH_TOKEN: ${{ secrets.GH_TOKEN }}
```
### Time out
The steps can have a failure condition linked to the execution time, thanks to the keyword *timeout-minutes*. For instance :
```
      - name: Run Unit Tests
        working-directory: ${{env.working-directory}}
        timeout-minutes: 5
        run: npm run ci:test
```

### Multiple configuration for developpment tool
You can also test several configurations simultaneously using a matrix. It will duplicate the job (adding a suffix containing the version number). The call to the version number variable is done as for the environment variables : *${{myVar}}*.
```
  CI-Front:
    runs-on: ubuntu-latest
    env:
      working-directory: ./front

    strategy:
      matrix:
        node-version: [14.x, 16.x]
```

# Security concerns & code quality pratices

In addition to the best practices we implemented and documented for this project, we wanted to implement security analysis within the CI system. For this purpose, we used a Github action that analyzes the Docker images built by the CI. 

Like Clair, this action scans the (Docker) image dependencies to detect possible known vulnerabilities. The scanner compares the image components with a database of flaws. It allows to list and categorize (low, medium, high, critical) the sources of security breaches in the project, and depending on its settings, cause a failure on the job. All the flaws found are described in detail and the scanner often proposes a fix (dependency update, version change).

Moreover, as there is no secure code without quality, we also implemented some code quality practices. So we find in our CI a linter, and unit tests. We would have liked (with more time) to integrate in our CI other elements like End to End tests, or automated code coverage in the CI.

# Our CI/CD

Here is our CI/CD implementation for the Doodle project:  [configuration CI](https://github.com/ValentinLorand/doodle/blob/master/.github/workflows/CI_master.yaml).