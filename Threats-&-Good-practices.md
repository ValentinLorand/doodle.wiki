## Libraries
Well known librairies are the most targeted ones (E.g. : [UAParser.js,  October 22 2021](https://therecord.media/malware-found-in-npm-package-with-millions-of-weekly-downloads/)) because they can compromise a massive amount of systems using this library.
1) Do not blindly trust famous librairies and packages
2) Run static dependencies analysis regularly (for example, a basic one : `npm audit`) or a regularly ran Github Action using cron :

<img src="https://github.com/ValentinLorand/doodle/blob/images/images/schedule.png?raw=true"></img>

## Scope & permissions
**Any account can be corrupted** and **any contributor might make use of social engineering** to do malicious actions : 
1) Embrace a strong role based access control (RBAC) policy : give users a precise role with precise permissions
2) Generate tokens with minimal permissions scopes and a short expiration