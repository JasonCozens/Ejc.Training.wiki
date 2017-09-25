# CommandLets
## Check Which Version You're Running
Powershell is advancing quickly and new functionality is added all the time.
The quickest way to find out what version you are running is with the ```$PSVersionTable``` expression.
```powershell
PS C:\> $PSVersionTable

Name                           Value
----                           -----
PSVersion                      5.1.15063.413
PSEdition                      Desktop
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0...}
BuildVersion                   10.0.15063.413
CLRVersion                     4.0.30319.42000
WSManStackVersion              3.0
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1

```
## List the Environment Variables
```powershell
Get-ChildItem Env:
```

### Useful Environemnt Variables

```powershell
$env:PSModulePath
```