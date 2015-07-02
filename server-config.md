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
- Obtain a wildcard certificate for the app domain and install it in IIS. Do not manually create the IIS site for this. The IIS site is created through sharepoint in the next step.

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

Should see new WepApplication in Central Admin > Application Management > Manage Web Applications. After creating the WepApp space you should see a new IIS site. Bind the wildcard certificate to this site through IIS. If using a self singed cert during development then install the cert on local development machine too.

##### References

- [New-SPWebApplication](http://tinyurl.com/n9lpvnt)
- [Get-SPWebApplication](http://tinyurl.com/p6wxb3k)
- [Set-SPWebApplication](http://tinyurl.com/p44254l)
- [Remove-SPWebApplication](http://tinyurl.com/pkukb8f)

SPWebApplications are IIS websites, SPSites are site collections and SPWeb are websites. Visit [SPWebApplication vs SPSite vs SPWeb](http://tinyurl.com/nsuztdk) for more information.

## Create an empty root site collection on the App Domain WebApplication

Run the [New-Site](../blob/master/powershell-scripts/New-Site.ps1) powershell script.

```powershell
> .\New-Site.ps1
```

Which will prompt you for

- `$Url`: The url where the site collection should be based on a WebApplication url. ex: https://gc-sp-apps.com/sites/SiteName or https://gc-sp-apps.com. For creating the site collection for the App Domain it should be a root site collection so in our example it should be https://gc-sp-apps.com.
- `$OnwerAlias`: "domain\account" to be the owner of the site collection.
- `$Template`[Optional]: The template to use for the site collection. Defaults to the Team Site template (STS#0). To find possible values run `Get-SPWebTemplate`. to find specific template by title: `Get-SPWebTemplate | where{$_.Title -eq "Team Site"}`. Provide the Name of the desired template to this function.

Should see new site collection in Central Admin > Application Management > View all site collections.

##### References

- [New-SPSite](http://tinyurl.com/q45cv7c)
- [Get-SPSite](http://tinyurl.com/pvpm4d9)
- [Move-SPSite](http://tinyurl.com/p6fzbh5)
- [Set-SPSite](http://tinyurl.com/pwsfsyx)
