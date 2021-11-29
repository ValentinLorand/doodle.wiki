The most important security is about the secrets. We need to protect our passwords and private keys. One solution to this is to setup a Vault server wich store all of our secrets. With this, we just need to protect one API KEY to access to the vault content.



## :one: Github secret
For this project, we decided to use github secrets. Github gives us the possibility to set Environment and Repository secrets.
Environment secrets are visible only in the specific environnement execution of the CI. Repository secrets are availables for all the environments of the concerned repository.

![](https://github.com/ValentinLorand/doodle/blob/images/images/github-secret.png)

### Scope

## :two: Environment variable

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