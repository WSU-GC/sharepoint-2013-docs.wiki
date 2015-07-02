# Server Configurations

**RUN ALL POWERSHELL SCRIPTS AS ADMIN**

The account running the commands will need to have **securityadmin** and **db_owner** roles in sql databases.

## App Domain

- sharepoint example domain: gc-sp.wsu.edu
- app example domain: gc-sp-apps.com

- Purchase/setup separate domain from the sharepoint domain for apps.
- point app domain to sharepoint web server in DNS (forward zone lookup).
  - ex: gc-sp-apps.com -> gc-sp.wsu.edu
- Create wildcard CNAME DNS record for app domain to also point at sharepoint web server.
  - ex: \*.gc-sp-apps.com -> gc-sp.wsu.edu
- Obtain a wildcard certificate for app domain.

## Creating a Web App for the App Domain using SSL

Use the [New-WebApplication](../blob/master/powershell-scripts/New-WebApplication.ps1) powershell script.

```powershell
> .\NewWebApplication.ps1
```

Which will prompt you for the following arguments:

- `$Name`: The friendly name of the WebApp. Will appear in Central Admin > Web Applications and in IIS.
- `$Url`: This cmdlet is for https WebApps so supply an https url.
- `$account`: provide "domain\account". used to run commands and provision DBs. See note from top of the page about necessary account permissions.
- `$HostHeader`[Optional]: This value will be used as the Server Name Indication in IIS.

After creating the WepApp space you should see a new IIS site. Bind the wildcard certificate to this site.

##### Reference

- [New-SPWebApplication](http://tinyurl.com/n9lpvnt)
- [Get-SPWebApplication](http://tinyurl.com/p6wxb3k)
- [Set-SPWebApplication](http://tinyurl.com/p44254l)
- [Remove-SPWebApplication](http://tinyurl.com/pkukb8f)

SPWebApplications are IIS websites, SPSites are site collections and SPWeb are websites. Visit [SPWebApplication vs SPSite vs SPWeb](http://tinyurl.com/nsuztdk) for more information.
