## Libraries
Well known librairies are the most targeted ones (E.g. : [UAParser.js,  October 22 2021](https://therecord.media/malware-found-in-npm-package-with-millions-of-weekly-downloads/)) because they can compromise a massive amount of systems using this library.
1) Do not blindly trust famous librairies and packages
2) Run static dependencies analysis regularly (for example, a basic one : `npm audit`) or a regularly ran Github Action using cron :
<img src="https://github.com/ValentinLorand/doodle/blob/images/images/schedule.png?raw=true"></img>

3) Setup email or sms to multiple persons alerting if such a CI does not pass so you can react quicker to threats, prevent them to happen or repair quicker.

     > "downtime perceived by end-users—that is, the people whose service is being interrupted—is inversely correlated with a Spearman correlation value of -0,37 () to the number of roles that receive alerts immediately" - [Cloud applications monitoring: An industrial study](https://www.sciencedirect.com/science/article/pii/S0950584920301452?via%3Dihub)


## Scope & permissions
**Any account can be corrupted** and **any contributor might make use of social engineering** to do malicious actions : 
1) Embrace a strong role based access control (RBAC) policy : give users a precise role with precise permissions
2) Generate tokens with minimal permissions scopes and a short expiration

## Social engineering
Implement security trainings in your company/team :
1) Send homemade and disabled phishing emails to sensibilize people on phishing
2) Do not plug in any USB key found in the corridor
3) Encrypt hard drives, on [Windows using Bitlocker](https://support.microsoft.com/en-us/windows/turn-on-device-encryption-0c453637-bc88-5f74-5105-741561aae838), sous [Linux avec LUKS par exemple](https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system), sur MacOS dans les réglages de Disques ou lors de l'installation.
4) Make local resources only available in LAN and use a VPN to access it from the internet.
5) Lock your sessions when leaving the computer

<img src="https://github.com/ValentinLorand/doodle/blob/images/images/email.png?raw=true"></img>

