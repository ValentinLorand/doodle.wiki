## Git security
Your personal git installation can also be compromised
1) Do not use login by password, git passwords are stored in `~/.git-credentials` in a clear format.
2) [Authenticate using an SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh). If your firewall doesn't allow you to use SSH, you can use the browser or [Github CLI with a personal access token.](https://cli.github.com/manual/gh_auth_login)

3) [Use GPG keys for commit signature](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits). It permits to prove that the code you pushed came from you, was protected by a 4096 bit private key, with a passphrase and wasn't changed/altered while sending it to the remote repository.

<img src="https://raw.githubusercontent.com/ValentinLorand/doodle/images/images/verified.png"></img>

4) Secure your Gitlab/Github/Bitbucket account with [2FA (two factor authentication)](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication)

5) Define a well defined Git flow, with cross-developer validations, merge requests, and do not short-circuit the CI and quality gates.

6) Implement a security policy, think about providing a long term support (LTS) version of your software

<img src="https://github.com/ValentinLorand/doodle/blob/images/images/security_policy.png?raw=true"></img>