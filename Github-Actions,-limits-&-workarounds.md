# What are Github Actions ? 

Github actions aim at automating worklows via a CI/CD system. It is thus possible to carry out the tests, and the build directly from github. One of the advantages of githubs actions is that they are community tools, like open source projects. The community develops and shares its github actions to the whole world. In the same mentality, it is possible to use github actions freely if our repository is public (only 2000min/month are free for privates repositories).

All these automation elements are very popular in the world of devops as deployment can be tested via github actions for instance. However, this community aspect is a flaw in terms of security.

# Limits 

# Work-arounds
<div style="text-align: justify">
We have identified two potential solutions. First of all there is a certification of github actions, in the sense that they are validated by Github. So they are logically safer than github actions from unknown people. 
If you can't find a version verified by Github, there is a solution but it takes time: you make a fork of the github action and you check the whole code, and you fix its state so that nobody adds malicious code. To choose within a duplicate, it is preferable to chose the most known Github actions projects as a basis for our fork because they could be tested by other users (we still have to check the code).
</div>