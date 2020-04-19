We can open a LiteDB database with several options.Lets look at the options

## Create Database with a password
```powershell
$dbPath = "C:\temp\LiteDB\passDatabase.db"
New-LiteDBDatabase -Path $dbPath -Credential (Get-Credential) -Verbose
```

## Connect Database
```powershell
$params =
@{
    #Path to the LiteDB database
    Database                     = 'C:\temp\LiteDB\passDatabase.db'

    #Only include this parameter if db is password protected
    Credential                   =  New-Object system.management.automation.pscredential -ArgumentList @('dummy',('mypassword' | ConvertTo-SecureString -AsPlainText -Force))

    # How database will be opened. Valid values are "Shared","Direct"
    Mode                         = 'Shared'

    # Open the database in readonly mode
    ReadOnly               = $false

    # Provide $true when upgrading to a newer version of LiteDB ( from v4 to v5)
    Upgrade                      = $false

    # Datafiles are always created with CultureInfo.CurrentCulture as their culture and with IgnoreCase as the compare option. The collation can be change by rebuilding the datafile.
    Collation                  = "en-US/IgnoreCase"

    # set a custom start size for the database
    InitialSize                  = 8KB

    # when set to $true null values will not be serialized
    DontSerializeNullValues      = $false

    # when set to $true whitespace will not be trimmed
    DontTrimWhitespace           = $false

    # when set to $true empty strings will not be converted to null
    DontConvertEmptyStringToNull = $false

    IncludeFields                = $false
}

Open-LiteDBConnection @Params
```
