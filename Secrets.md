The most important security concern is about the secrets. We need to protect our passwords and private keys. One solution to this is to set up a Vault server wich store all of our secrets. With this, we just need to protect one API KEY to access to the vault content. We can also seal / unseal the database as we wish. We decided to not use a Vault server because of the small size of the project and the little time we had.

## :one: Github secrets
For this project, we decided to use Github secrets. Github gives us the possibility to set Environment and Repository secrets.
Environment secrets are visible only in a specific environnement of execution of the CI. Repository secrets are availables for all the environments of the concerned repository.

![](https://github.com/ValentinLorand/doodle/blob/images/images/github-secret.png)

Thanks to these environment secrets, the CI is able to start all the services of the application. In fact, some secrets are tokens and gives  privileges to the CI to makes some actions in the repository. 

## :two: Tokens

With github, we can generate a personal token in the user's settings. This token can be used to do some automatic actions as the concerned user. 

Before generating a token, we must define the scopes of the token. A secure pratice is to only select the necessary scopes to reduce as possible de access rights of the token.

![](https://github.com/ValentinLorand/doodle/blob/images/images/scopes.png)

Unfortunately, it's not a very secure way because all the actions are done by taking the name of the user. A better secure way would be to create a 'fake' account which is only useful for automatic tasks.

Thanks to Github Actions, it is possible to use a GITHUB_TOKEN directly in the CI. Each time the CI is starting, github creates a new token that can only be used once. Then, we can use this token to do some actions like a commit, a merge, a release, a push. In doing so, we can prevent a corrupted CI component to save a token and use it later for malicious purposes.

## :three: Environment variable

In order to protect **MYSQL** credentials and some other variables which depending of the environment, we created a `.env` file which is necessary to start the containers running the services.

Here, you can find an example of env file :

```env
MYSQL_ROOT_PASSWORD=<password>
MYSQL_DATABASE=<database>
MYSQL_USER=<user>
MYSQL_PASSWORD=<password>

HOSTNAME_ETHERPAD=<hostname>
HOSTNAME_MAIL=<hostname>
HOSTNAME_DB=<hostname>
```

This allows us not to put our secrets directly into our source code. Push our secrets in the github repository is a bad security practise. When it comes to security, having all the information in one place is never a good idea.