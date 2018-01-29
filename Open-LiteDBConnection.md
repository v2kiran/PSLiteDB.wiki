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

    # How database will be opened. Valid values are "Shared","Exclusive","ReadOnly"
    Mode                         = 'Shared'

    # By default Journal is enabled. For faster writes you may want to disable journal(at your own risk)
    DisableJournal               = $false

    # Provide $true when upgrading to a newer version of LiteDB
    Upgrade                      = $false

    # date format used to store date field values
    UtcDate                      = $null

    # Max number of pages in cache. After this size, flush data to disk to avoid high memory usage. default = 5000
    # if you have lots of memory you can set this to a higher value for faster operations
    CacheSize                    = 5000

    # set a custom start size for the database
    InitialSize                  = 8KB

    # set a max limit for the database size. 
    LimitSize                    = 8GB

    # Timeout for waiting on unlock operations (thread lock and locked file)
    TimeOut                      = New-TimeSpan -Minutes 1

    # values of 0-255. 0 means 'none' the default, while 255 means log everything(Debug messages from database).
    #0=NONE,255=FULL,64= CACHE,4=COMMAND,128=DISK,1=ERROR,32=JOURNAL,8=LOCK,16=QUERY,2=RECOVERY
    Log                          = 0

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
