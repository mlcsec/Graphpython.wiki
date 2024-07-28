Explore demonstrations of Graphpython's wide range of functionalities below. For further information please visit the [Commands](https://github.com/mlcsec/Graphpython/wiki/Commands) page.

# Outsider

## Invoke-ReconAsOutsider

Perform unauthenticated external recon of the target domain like AADInternal's [Invoke-ReconAsOutsider](https://github.com/Gerenios/AADInternals/blob/master/KillChain.ps1#L8):

![](https://github.com/mlcsec/Graphpython/blob/main/.github/reconasoutsider.png)

## Invoke-UserEnumerationAsOutsider

Perform username enumeration for the target domain like AADInternal's [Invoke-UserEnumerationAsOutsider](https://github.com/Gerenios/AADInternals/blob/master/KillChain.ps1#L283):

![](https://github.com/mlcsec/Graphpython/blob/main/.github/invokeuserenum.png)

<br>

# Authentication

## Get-GraphTokens

Obtain MS Graph tokens via device code authentication (can also be used for device code phishing):

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getgraphtokens.png)

## Get-TenantID

Identify tenant ID for the target domain:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/gettenantid.png)

## Invoke-RefreshToAzureManagementToken

A valid refresh token can be used to generate access tokens for a [variety of services](https://github.com/mlcsec/Graphpython/blob/main/wiki#authentication), Azure Management for example shown below. The `--use-cae` switch can be included to use **Continuous Access Evaluation (CAE)** to obtain an access token that's valid for 24 hours:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/refreshtoazuremanagement.png)

The returned access token can then be used to authenticate to Azure via the Az PowerShell module:
```
PS > Connect-AzAccount -AccessToken eyJ0eXAi... -AccountId user@domain.onmicrosoft.com -Tenant 42838115-fbda-497e-b273-30944ff2786e

Subscription name    Tenant
-----------------    ------
Azure subscription   42838115-fbda-497e-b273-30944ff2786e
```

## Invoke-RefreshToMSGraphToken

Obtaining a new MS Graph token using the refresh token previously captured:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/refreshtomsgraph.png)

## Invoke-CertToAccessToken

If you stumble across an enterprise application certificate (.pfx) you can use it to request a valid MS Graph access token. 

> The enterprise application must have the corresponding .crt, .pem, or .cer in the application's certificates & secrets configuration otherwise you'll receive 401 client errors as the .pfx used to sign the client assertion won't be registered with the application

![](https://github.com/mlcsec/Graphpython/blob/main/.github/certtoaccesstoken.png)

The [Get-Application](https://github.com/mlcsec/Graphpython/wiki/Demos#get-application) command can be used to identified the Graph permissions assigned to the compromised application.

## Invoke-ESTSCookieToAccessToken

Obtain an MS Graph token for a selected client (MSTeams, MSEdge, AzurePowershell) from a captured ESTSAUTH or ESTSAUTHPERSISTENT cookie:

> ESTSAUTH and ESTSAUTHPERSISTENT cookies are often captured via successful Evilginx phishes

![](https://github.com/mlcsec/Graphpython/blob/main/.github/estsauthcookie.png)

<br>

# Post-Auth Enumeration

## Get-CurrentUser

Display details for the current user token:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getcurrentuser.png)

## Get-User

Get all users within the organisation and filter output via the `--select` option:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getuser-all.png)

User object can be supplied as user ID or User Principal Name to get the details of a specific user:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getuser.png)

## Get-Group

Similarly to the above `Get-Group` can be used to dump all groups or select information regarding a specific group:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getgroup.png)

## Get-UserPrivileges

Identifies assigned directory roles, Administrative Units, and Group membership information for the current user of target user:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getuserprivileges.png)

## Get-Domains

Get the properties and relationships of domain objects:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getdomains.png)

## Get-Application

Get details relating to the target application and now dynamically resolves the `requiredResourceAccess` attribute which contains Graph API role IDs assigned to the application:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getapplication.png)

## List-RecentOneDriveFiles

List recent OneDrive files belonging to current user:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/listrecentonedrivefiles.png)

<br>

# Post-Auth Exploitation

## Invite-GuestUser

Invite a malicious guest user to the target environment:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/inviteguestuser.png)

## Find-PrivilegedRoleUsers

Loops through 27 of the most privileged directory roles in Entra and displays any assignments to help identify high-value targets:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/findprivilegedroleusers.png)

## Assign-PrivilegedRole

Assign a privileged role via template ID to a user or group and define permission scope:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/assignprivilegedrole.png)


## Find-PrivilegedApplications

Applications can be granted privileged Graph API permissions via 'Grant admin consent...' option for permissions marked 'Admin consent required':

![](https://github.com/mlcsec/Graphpython/blob/main/.github/apiperms.png)

The `Find-PrivilegedApplications` command helps to identify high-value apps that have already been assigned with privileged permssions:

1. identifies all enterprise/registered applications within Entra (no default Microsoft ones included)
2. finds the service principal ID for each application
3. enumerates app role assignments for each application service principal
4. cross-references assigned app role IDs and data against .github/graphpermissions.txt
5. displays assigned role name and description

![](https://github.com/mlcsec/Graphpython/blob/main/.github/findprivilegedapps.png)

## Add-ApplicationCertificate

Maintain persistence by adding a malicious certificate to an application:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addapplicationcertificate.png)

The new certficate as seen in the Azure portal:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addapplicationcertificate-portal.png)

You can then authenticate as the application service principal with `Invoke-CertToAccessToken` using the `.pfx` from when the certificate was created. Guidance provided in the tool output for creating a new certificate:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addapplicationcertificate-gen.png)

## Add-ApplicationPermission

Adds desired Graph API permission to target application ID. If the role is privileged it will prompt the user to confirm whether to attempt to grant admin consent (via the `beta/directory/consentToApp` endpoint) using the current privileges:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addapplicationpermission.png)

> NOTE: if the admin consent grant attempt fails with 400 error the token likely doesn't have the necessary scope/permissions assigned

The permission update succeeded in this instance and the application API permission is assigned however the admin consent grant obviously failed:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/azureperms1.png)

Once you obtain the necessary permissions or compromise a privileged token then the `Grant-AppAdminConsent` command can be used to grant admin consent to the role that was added for the target app ID:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/grantappadminconsent.png)

Verified in the Azure portal:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/azureperms2.png)

Or you can use the `Get-Application` command:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getapplication-verified.png)


## Spoof-OWAEmailMessage

Send emails using a compromised user's Outlook mail box. The `--id` parameter can be used to send emails as other users within the organistion.

> Mail.Send permission REQUIRED for `--id` spoofing

Options:
1. Compromise and auth as an application service principal with the `Mail.Send` permission assigned then use `Spoof-OWAEmailMessage`
2. Obtain Global Admin/Application Admin/Cloud Admin permissions or assign role to an existing owned user with `Assign-PrivilegedRole` -> then add a password/certifcate and `Mail.Send` permission to an enterprise app -> auth as the app service principal and then use `Spoof-OWAEmailMessage`

![](https://github.com/mlcsec/Graphpython/blob/main/.github/spoofowaemailcommand.png)

The content of `--email email.txt` for reference:

```
Morning,

Please use following login for the devops portal whilst the main app is down:

https://malicious/login

Regards,

MC 
```
> I've not tested any HTML or similar formatted emails but in theory anything that works in Outlook normally should render correctly if supplied via `--email`.

Can see the email in the target users Outlook:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/spoofowaemail.png)


## Find-DynamicGroups

Identify groups with dyanmic group membership rules that can be abused:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/finddynamicgroups.png)

In this instance you could create a new user (`Create-NewUser`) with 'admin' in their UPN to be assigned to the Dynamic Admins group. Or you could update the user's Department property via `Update-UserProperties`:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/updateuserproperties.png)

And then use `Get-UserProperties` to to confirm the property has been updated:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getuserproperties.png)

The user is then dynamically added to the IT group:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getgroupmember-dynamic.png)

## Find-UpdatableGroups

Identify groups that can be updated with the current user's permissions:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/findupdatablegroups.png)

## Invoke-Search

The `--search` and `--entity` flags can be used to search for sensitive strings across various o365 services such as the user's OneDrive or mailbox. Identified search strings will be highlighted green in the output:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/invokesearch.png)

<br>

# Post-Auth Intune Enumeration

## Get-ManagedDevices

List Intune managed devices then select and display device properties such as name, os version, and username:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getmanageddevices.png)

## Get-UserDevices

Similarly you can identify all Intune managed devices and details belonging to a specific user by supplying their Entra User ID or their User Principal Name using the `--id` flag:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getuserdevices.png)

## Get-DeviceCompliancePolicies

Identify details for assigned device compliance policies:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getdevicecompliancepolicies.png)

## Get-DeviceConfigurationPolicies

Identify all created device configuration policies across the Intune environment with colour highlighting for policies with active/no assignments. This includes Antivirus (Defender), Disk encryption (Bitlocker), Firewall (policies and rules), EDR, and Attack Surface Reduction (ASR):

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getdeviceconfigurationpolicies.png)

In the example above you can see an ASR policy in place which is assigned to all users and devices, however members of group ID `bf74...` are excluded. There is a Bitlocker policy but it hasn't been assigned to any devices.

<br>

# Post-Auth Intune Exploitation

## Display-AVPolicyRules

Display the rules for a Microsoft Defender Antivirus policy deployed via Intune:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/displayavpolicyrules.png)

## Get-ScriptContent

First dump any available device management scripts:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/dump-devicemanabenentscritps.png)

Then use `Get-ScriptContent` to fetch the PowerShell script content:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getscriptcontent.png)

## Backdoor-Script

Identify a pre-existing device management script you want to add malicious code to and get it's content:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getscriptcontent-new.png)

Create a new script locally with the existing content and your malicious code added:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/createdirbackdoored.png)

Supply the backdoored script to the `--script` flag which will then patch the existing script:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/backdoorscript.png)


## Deploy-MaliciousScript

Create a new script with desired properties (signature check, run as account, etc.):

![](https://github.com/mlcsec/Graphpython/blob/main/.github/deploymaliciousscript.png)

Verified creation and assignment options in Microsoft Intune admin center:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/deploymaliciousscript-intuneportal.png)

> NOTE: Used 'Deploy-PrinterSettings.ps1' as the actual script name instead of supplied value to `--script`. Recommended updating this in code to suit target env.

Another option here instead of running a beacon could be to deploy a PowerShell script to all devices that creates a malicious 'Company Login Portal' desktop shortcut that points to an Evilginx lure:

```powershell
# define target url and shortcut name
$targetUrl = "https://malicious.com/login"
$shortcutName = "New Company Login Portal.url"

# get path to user's desktop
$DesktopPath = [System.Environment]::GetFolderPath('Desktop')

# combine path
$shortcutPath = [System.IO.Path]::Combine($DesktopPath, $shortcutName)

# .url file content
$urlContent = @"
[InternetShortcut]
URL=$targetUrl
"@

# write .url file
$urlContent | Out-File -Encoding UTF8 -FilePath $shortcutPath

# Optional: 
# - set the icon of the shortcut to appear legit
# $iconPath = "C:\Path\To\Icon.ico"
# $shortcut = (New-Object -ComObject WScript.Shell).CreateShortcut($shortcutPath)
# $shortcut.IconLocation = $iconPath
# $shortcut.Save()
```

## Deploy-MaliciousWebLink

Create and deploy a shortcut to an attacker controlled Windows web app link and apply to all user devices:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/deploymaliciousweblink3.png)

Creation of the app can be confirmed with `Dump-WindowsApps`:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/dumpwindowsapps.png)

Or verified via the Intune portal:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/deploymaliciousweblink2.png)

This will then be deployed to all Intune enrolled users/devices and can be seen in Company Portal as installed:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/webapplink-salesportal.png)

The `.url` file is added to the user's Start Menu Programs folder: 

> NOTE: The `.url` file created on the hosts will be the provided Display Name with `.url` extension.

```
C:\Users\User\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Sales Portal.url
```

![](https://github.com/mlcsec/Graphpython/blob/main/.github/webapplink-dir.png)

Which can be found when searching for the word portal in the Windows start menu:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/webapplink-start.png)

> UPDATE: Creating an option to deploy a new powershell script to all devices that will copy the link to the user's desktop as part of the command flow

For now the following script can be deployed with `Deploy-MaliciousScript` to achieve this:

```powershell
# path to the current user's Start Menu Programs folder
$startMenuPath = [System.IO.Path]::Combine($env:APPDATA, 'Microsoft\Windows\Start Menu\Programs')

# grab the .url file that's created
$sourceFile = [System.IO.Path]::Combine($startMenuPath, 'Sales Portal.url')

# get current user's desktop path
$desktopPath = [System.Environment]::GetFolderPath('Desktop')

# destination file
$destinationFile = [System.IO.Path]::Combine($desktopPath, 'Sales Portal.url')

# copy shortcut to desktop
Copy-Item -Path $sourceFile -Destination $destinationFile -Force
```
Once executed the link can be seen on the user's desktop:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/webapplink-desktop.png)

## Add-ExclusionGroupToPolicy

Instead of updating or removing an AV, ASR, Bitlocker etc. policy you can simply add an exclusion group which will keep any groups members (users/devices) exempt from the policy rules in place.

Take the following Attack Surface Reduction (ASR) policy:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addexclusiongroup1.png)

Currently assigned to all users and devices:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addexclusiongroup2.png)

Adding an exclusion group to the ASR policy above:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addexclusiongroup3.png)

Verify the changes have been applied and Excluded Group ID has been added to the ASR policy:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/addexclusiongroup4.png)

<br>

# Cleanup

## Remove-GroupMember

Check the members of the target group:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getgroupmember2.png)

Remove the group member by first supplying the groupid and object id to the `--id` flag:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/removegroupmember.png)

Confirm that the object has been removed from the group:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/getgroupmemberafter.png)

<br>

# Locators

## Locate-ObjectID

Any unknown object IDs can be easily located:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/locateobjectid2.png)

## Locate-PermissionID

Graph permission IDs applied to objects can be easily located with detailed explaination of the assigned permissions:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/locatepermissionid.png)

I've also added the ability to search via permission name whihc highlights details for Application and Delegated assignments:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/locatepermissionid2.png)

## Locate-DirectoryRole

Locate Entra directory role information for supplied template ID or role name:

![](https://github.com/mlcsec/Graphpython/blob/main/.github/locatedirectoryrole.png)
