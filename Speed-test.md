## Insert _30,000_ Records with 4 properties - 2 minutes

***

```powershell
#create database
$dbPath = "C:\temp\LiteDB\speedtest.db"
New-LiteDBDatabase -Path $dbPath -Verbose

#Connect Database
Open-LiteDBConnection -Database $dbPath

#Create a Collection.
New-LiteDBCollection -Collection P1

# verify that the collection was created.
Get-LiteDBCollectionName

# start timing the operation
$watch = [System.Diagnostics.Stopwatch]::new()
$watch.Start()

#Insert 30000 records
1..30000 | Foreach-Object {
    [PSCustomObject]@{
        FirstName  = "user-{0}" -f $_
        LastName   = "lastname-{0}" -f $_
        Age        = $_
        Date =   Get-Date
        Long =  (Get-Date).Ticks

    }
} | ConvertTo-LiteDBBSON | Add-LiteDBDocument -Collection P1 -BulkInsert -BatchSize 5000


# stop timing
$watch.Stop()

# view results
$watch
```