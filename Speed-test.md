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

#Insert 30000 records
1..30000 | Foreach-Object {
    [PSCustomObject]@{
        FirstName  = "user-{0}" -f $_
        LastName   = "lastname-{0}" -f $_
        Age        = $_
        Occupation = "Singer{0}" -f $_
    }
} | ConvertTo-LiteDBBSON | Add-LiteDBDocument -Collection P1
```