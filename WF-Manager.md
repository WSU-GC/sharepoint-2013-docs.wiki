# Trusted Security Token Issuer
When adding the WF manager you might need to update the trusted security token issuer. 

```powershell
New-SPTrustedSecurityTokenIssuer -Certificate $cert -Name <FriendlyName> -RegisteredIssuerName "00000005-0000-0000-c000-000000000000@*"
```

[Full Blog Article](http://blogs.msdn.com/b/feseca/archive/2014/09/23/how-to-update-outboundcertificate-in-workflow-manager-and-sharepoint.aspx)