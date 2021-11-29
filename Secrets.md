The most important security concern is about the secrets. We need to protect our passwords and private keys. One solution to this is to set up a Vault server wich store all of our secrets. With this, we just need to protect one API KEY to access to the vault content. We can also seal / unseal the database as as we wish. We decided to not use a Vault server because of the small size of the project.

## :one: Github secrets
For this project, we decided to use Github secrets. Github gives us the possibility to set Environment and Repository secrets.
Environment secrets are visible only in a specific environnement of execution of the CI. Repository secrets are availables for all the environments of the concerned repository.

![](https://github.com/ValentinLorand/doodle/blob/images/images/github-secret.png)

## :two: Tokens

## :three: Environment variable

In order to protect the Mysql credentials and some others variables which depending of the environment, we created a .env file which is necessary to start the applications.

```env
MYSQL_ROOT_PASSWORD=<password>
MYSQL_DATABASE=<database>
MYSQL_USER=<user>
MYSQL_PASSWORD=<password>

HOSTNAME_ETHERPAD=<hostname>
HOSTNAME_MAIL=<hostname>
HOSTNAME_DB=<hostname>
```