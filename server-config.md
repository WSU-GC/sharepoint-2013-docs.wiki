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
- `$HostHeader`[Optional]: This value will be used as the Server Name Indication in IIS. Leave this blank for the app domain WebApp.

Should see new WepApplication in Central Admin > Application Management > Manage Web Applications. After creating the WepApp space you should see a new IIS site. Bind the wildcard certificate to this site through IIS. If using a self singed cert during development then install the cert on local development machine as a trusted root authority. If this is for the App Domain, ensure that the server name indication is blank in IIS.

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
- [Get-SPWebTemplate](http://tinyurl.com/p253bqp)

## Configure Subscription Settings Service

Run [Configure-SubscriptionSettingsService](../blob/master/powershell-scripts/Configure-SubscriptionSettingsService.ps1)

```powershell
> .\Configure-SubscriptionSettingsService.ps1
```

Which will prompt you for

- `$account`: "domain\account" to run the commands and configure the DBs behind the scenes.

##### References

- [Get-SPServiceInstance](http://tinyurl.com/oacohgq)
- [Set-SPServiceInstance](http://tinyurl.com/oo7swjr)
- [New-SPServiceApplicationPool](http://tinyurl.com/pq69u5s)
- [New-SPSubscriptionSettingsServiceApplication](http://tinyurl.com/p8omug4)
- [New-SPSubscriptionSettingsServiceApplicationProxy](http://tinyurl.com/nzwfs3a)

## Configure App Manager Service

Run [Configure-AppManagerService](../blob/master/powershell-scripts/Configure-AppManagerService.ps1)

```powershell
> .\Configure-AppManagerService.ps1
```

Which will prompt you for

- `$account`: "domain\account" to run the commands and configure the DBs behind the scenes.

##### References

- [Get-SPServiceInstance](http://tinyurl.com/oacohgq)
- [Set-SPServiceInstance](http://tinyurl.com/oo7swjr)
- [New-SPServiceApplicationPool](http://tinyurl.com/pq69u5s)
- [New-SPAppManagementServiceApplication](http://tinyurl.com/o9oa9vm)
- [New-SPAppManagementServiceApplicationProxy](http://tinyurl.com/our5h9h)

## Set App Domain and Prefix

Run [Set-AppDomain](../blob/master/powershell-scripts/Set-AppDomain.ps1)

```powershell
> .\Set-AppDomain.ps1
```

Which will prompt you for
- `$Domain`: the app domain. Do not include the protocol. ex: gc-sp-apps.com
- `$Prefix`: the prefix to append to the random app ids. ex: app.

##### References

- [Set-SPAppDomain](http://tinyurl.com/oxok6l2)
- [Set-SPAppSiteSubscriptionName](http://tinyurl.com/p9ly9yv)

## Create App Catalog

Run the [New-Site](../blob/master/powershell-scripts/New-Site.ps1) powershell script. View Create an empty root site collection on the App Domain WebApplication section from above for more information.

-`$Url` should be of the sharepoint domain. ex: https://gc-sp.wsu.edu/sites/app-catalog
- `$Template` should be "APPCATALOG#0". To confirm this run `Get-SPWebTemplate | where{$_.Title -like "*catalog*"}`.

**COMPLETE!!** Should be ready to [publish apps](publishing-high-trust-apps)

## Business Connectivity Services
Needed to start state service, start BCS service, start and configure secure store.

**need to add powershell commands for each**

Use the [New-StateService](../blob/master/powershell-scripts/New-StateService.ps1) powershell script.
```powershell
> .\New-StateService.ps1
```

Start the state service
```powershell
New-SPStateServiceApplication -Name "State Service Application 1"
```
or (more config options)
```powershell
New-SPStateServiceDatabase -Name "State Service Database" | New-SPStateServiceApplication -Name "StateServiceApp1" | New-SPStateServiceApplicationProxy -DefaultProxyGroup
```


configure secure store through powershell

```powershell
$usernameField = New-SPSecureStoreApplicationField -Name "UserName" -Type WindowsUserName -Masked:$false

$passwordField = New-SPSecureStoreApplicationField -Name "Password" -Type WindowsPassword -Masked:$true

$fields = $usernameField,$passwordField


$userClaim = New-SPClaimsPrincipal -Identity "CONTOSO\janedoe" -IdentityType WindowsSamAccountName

$contosoTargetApp = New-SPSecureStoreTargetApplication -Name "ContosoTargetApplication" -FriendlyName "Contoso Target Application" -ApplicationType Group

New-SPSecureStoreApplication -ServiceContext http://contoso -TargetApplication $contosoTargetApp -Fields $fields -Administrator $claimUser
```

create business connectivity services through powershell
```powershell
New-SPBusinessDataCatalogServiceApplication -ApplicationPool "SharePoint Web Services Default" -DatabaseName "ContosoBdcDB" -DatabaseServer "CONTOSO\SharePoint" -Name "ContosoServiceApp"
```





#### References
- [Overview of BCS](https://msdn.microsoft.com/en-us/library/office/jj163975.aspx)
- [Start BCS Service](https://technet.microsoft.com/en-us/library/jj683107.aspx)
- [Configure Secure Store Service](https://technet.microsoft.com/en-us/library/ee806866.aspx)
- [Configure State Service](https://technet.microsoft.com/en-us/library/ee704548.aspx)

## References

- [mdsn on premise sharepoint configuration](http://tinyurl.com/o5tru2c)
- [Configuring app environment](http://tinyurl.com/q93frkt)
-
