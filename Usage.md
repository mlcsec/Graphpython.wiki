This page documents the available arguments and switches for Graphpython.

```
usage: Graphpython [-h] [--command COMMAND] [--list-commands] [--token TOKEN] [--estsauthcookie ESTSAUTHCOOKIE] [--use-cae] [--cert CERT]
                   [--domain DOMAIN] [--tenant TENANT] [--username USERNAME] [--secret SECRET] [--id ID] [--select SELECT] [--query QUERY]
                   [--search SEARCH] [--entity {driveItem,message,chatMessage,site,event}] [--device {Mac,Windows,AndroidMobile,iPhone}]
                   [--browser {Android,IE,Chrome,Firefox,Edge,Safari}] [--only-return-cookies]
                   [--mail-folder {Allitems,inbox,archive,drafts,sentitems,deleteditems,recoverableitemsdeletions}] [--top TOP]
                   [--script SCRIPT] [--email EMAIL]
```

## General

- `-h, --help` - Show the help message and exit

```
Graphpython -h
```

<br>

- `--command COMMAND` - specify the command to execute  

```shell
Graphpython --command get-currentuser --token token
```

<br>

- `--list-commands` - list all available commands  

```shell
Graphpython --list-commands
```

<br>

## Authentication

- `--token TOKEN` - provide a Microsoft Graph access token or refresh token for FOCI abuse
    - can either supply the token raw or from a file

```shell
Graphpython --command get-user --token eyJ0...
Graphpython --command find-privilegedapplications --token token.txt 
Graphpython --command invoke-refreshtoazuremanagementtoken --token refreshtoken.txt --tenant <tenantid>
```

<br>

- `--estsauthcookie ESTSAUTHCOOKIE` - Use 'ESTSAuth' or 'ESTSAuthPersistent' cookie  

```shell
Graphpython --estsauthcookie YOUR_COOKIE
```

<br>

- `--use-cae` - Enable Continuous Access Evaluation (CAE). This adds 'cp1' as a client claim to obtain an access token valid for 24 hours  

```shell
Graphpython --use-cae
```

<br>

- `--username USERNAME` - Provide a username or a file containing usernames for user enumeration as an outsider  

```shell
Graphpython --command invoke-userenumerationasoutsider --username users@company.com/users.txt
```

<br>

- `--cert CERT` - Path to an X509Certificate (.pfx file)  

```shell
Graphpython --cert /path/to/certificate.pfx
```

<br>

- `--domain DOMAIN` - Specify the target domain  

```shell
Graphpython --command invoke-reconasoutsider --domain company.com
```

<br>

- `--tenant TENANT` - Specify the target tenant ID  

```shell
Graphpython --tenant YOUR_TENANT_ID
```

<br>

- `--secret SECRET` - Enterprise application secret for accessing tokens (used with `invoke-appsecrettoaccesstoken` command)  
```shell
  Graphpython --secret YOUR_SECRET
```

<br>

## Target

- `--id ID` - ID of the target object  

```shell
Graphpython --id OBJECT_ID
```

<br>

- `--select SELECT` - Specify fields to select from the output  

```shell
Graphpython --select id,displayName
```

<br>

- `--query QUERY` - Raw API query URL (GET only)  

```shell
Graphpython --query https://graph.microsoft.com/v1.0/users
```


## Search

> Only used with `Invoke-Search`

- `--search SEARCH` - Search string for querying  
```shell
Graphpython --command invoke-search --search "password" --entity driveItem --token token
```

<br>

- `--entity {driveItem,message,chatMessage,site,event}` - specify the type of entity to search for:
  - `driveItem`: OneDrive items
  - `message`: Mail messages
  - `chatMessage`: Teams chat messages
  - `site`: SharePoint sites
  - `event`: Calendar events  

```shell
Graphpython --command invoke-search --search "credentials" --entity driveItem --token token
```


<br>

## User-Agents

- `--device {Mac,Windows,AndroidMobile,iPhone}` - Specify the device type for User-Agent forging  
```shell
Graphpython --device Windows
```

<br>

- `--browser {Android,IE,Chrome,Firefox,Edge,Safari}` - Specify the browser type for User-Agent forging  
```shell
Graphpython --browser Chrome
```

<br>

- `--only-return-cookies` - Only return cookies from the request (used with `open-owamailboxinbrowser` command)  
```shell
Graphpython --only-return-cookies
```

<br>

## Mail

> Only used with `Dump-OWAMailbox`

- `--mail-folder FOLDER` - pecify the mail folder to dump using the `dump-owamailbox` command  
    - Allitems
    - inbox
    - archive
    - drafts
    - sentitems
    - deleteditems
    - recoverableitemsdeletions

```shell
Graphpython --command dump-owamailbox --mail-folder inbox --token token --top 10 # displays top 10 emails
Graphpython --command dump-owamailbox --mail-folder inbox --id <userid/upn> --token token # dump target user mailbox
```

<br>

- `--top TOP` - Number of messages to retrieve (integer)  
```shell
Graphpython --top 50
```

<br>

## Payloads

- `--script SCRIPT` - File containing the script content for `deploy-maliciousscript` or `backdoor-script`  
```shell
Graphpython --command deploy-maliciousscript --script malicious.ps1 --token intunetoken
```

<br>

- `--email EMAIL` - File containing OWA email message body content for `spoof-owaemailmessage`  
```shell
Graphpython --command spoof-owaemailmessage [--id <userid to spoof>] --token token --email email-body.txt
```