# Server Configurations

- sharepoint example domain: gc-sp.wsu.edu
- app example domain: gc-sp-apps.com

## App Domain

- Purchase/setup separate domain from the sharepoint domain for apps.
- point app domain to sharepoint web server in DNS (forward zone lookup).
  - ex: gc-sp-apps.com -> gc-sp.wsu.edu
- Create wildcard CNAME DNS record for app domain to also point at sharepoint web server.
  - ex: \*.gc-sp-apps.com -> gc-sp.wsu.edu

## Creating a Web App for the App Domain using SSL
