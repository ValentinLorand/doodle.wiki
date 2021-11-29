## Libraries
Well known librairies are the most targeted ones (E.g. : [UAParser.js,  October 22 2021](https://therecord.media/malware-found-in-npm-package-with-millions-of-weekly-downloads/)) because they can compromise a massive amount of systems using this library.
1) Do not blindly trust famous librairies and packages
2) Run static dependencies analysis regularly (for example, a basic one : `npm audit`)

## Scope & permissions
**Any account can be corrupted** and **any contributor might make use of social engineering** to do malicious actions : 
1) Embrace a strong role based access control (RBAC) policy : give users a precise role with precise permissions
2) Generate tokens with minimal permissions scopes and a short expiration

## Git security
Your personal git installation can also be compromised
1) Do not use login by password, git passwords are stored in `~/.git-credentials` in a clear format.
2) [Authenticate using an SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh). If your firewall doesn't allow you to use SSH, you can use the browser or [Github CLI with a personal access token.](https://cli.github.com/manual/gh_auth_login)

3) [Use GPG keys for commit signature](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits). It permits to prove that the code you pushed came from you, was protected by a 4096 bit private key, with a passphrase and wasn't changed/altered while sending it to the remote repository.

<img src="https://raw.githubusercontent.com/ValentinLorand/doodle/images/images/verified.png"></img>

4) Secure your Gitlab/Github/Bitbucket account with [2FA (two factor authentication)](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication)

5) Define a well defined Git flow, with cross-developer validations, merge requests, and do not short-circuit the CI and quality gates.