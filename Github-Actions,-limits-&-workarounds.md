# What are Github Actions ? 

Github actions aims at automating worklows via a CI/CD system. It is thus possible to carry out the tests, and the build directly from github. One of the advantages of githubs actions is that they are community tools, like open source projects. The community develops and shares its github actions to the whole world. In the same mentality, it is possible to use github actions freely if our repository is public (only 2000min/month are free for privates repositories).

All these automation elements are very popular in the world of devops as deployment can be tested via github actions for instance. However, this community aspect is a flaw in terms of security.

# Github actions we used in the project

Here are some Github actions we used:
- [Semantic release action](https://github.com/cycjimmy/semantic-release-action) generates release notes with each push on master, closes the issues and comment them (depending on commit message).
- [Scan action](https://github.com/anchore/scan-action) analyze docker images
- [Docker actions](https://github.com/marketplace/actions/build-and-push-docker-images) official Docker actions to build and push images

# Limits 

Here are the two black points that we found in the use of github actions: the management of the credentials of the different services used via the Github actions, and the security of the action itself. Indeed, many services require credentials in order to connect: cloud storage, paid services, access to servers, or simply publishing comments on a repository. As github actions are community based, it is difficult to check the reliability of the commits made there (the same problem exists when using an open-source tool).

# Work-arounds

We have identified some solutions. First of all there is a certification of github actions, in the sense that they are validated by Github. So they are logically safer than github actions from unknown people. If you can't find a version verified by Github, there is a solution but it takes time: you make a fork of the github action and you check the whole code, and you fix its state so that nobody adds malicious code. To choose within a duplicate, it is preferable to chose the most known Github actions projects as a basis for our fork because they could be tested by other users (we still have to check the code).

Concerning the credential issue, we explore a great solution : [Github secrets](https://github.com/ValentinLorand/doodle/wiki/Github-secrets). You will find using the hyperlink all the elements on them, and how we manage to use them in our CI/CD. 

# Documentation

The official documentation is very rich and clear, so don't hesitate to stop by: [Understanding Github actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions).