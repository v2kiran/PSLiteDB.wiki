Import-Module PSLiteDB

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
$time_bsonconversion = [System.Diagnostics.Stopwatch]::new()
$time_bsonconversion.Start()

#Insert 30000 records
$array = 1..30000 | ForEach-Object {
    [PSCustomObject]@{
        FirstName = "user-{0}" -f $_
        LastName  = "lastname-{0}" -f $_
        Age       = $_
        Date      = Get-Date
        Long      = (Get-Date).Ticks

    }
} | ConvertTo-LiteDBBSON -As Array

# stop timing
$time_bsonconversion.Stop()

# start timing for insert
$time_bsonInsert = [System.Diagnostics.Stopwatch]::new()
$time_bsonInsert.Start()

Add-LiteDBDocument -Collection P1 -BsonDocumentArray $array -BatchSize 10000 -BulkInsert

# stop timing
$time_bsonInsert.Stop()


# view results
$time_bsonconversion
$time_bsonInsert

<#

Time to Convert 30,000 PSObjects to BSON = 1 min 35 seconds

IsRunning Elapsed          ElapsedMilliseconds ElapsedTicks
--------- -------          ------------------- ------------
    False 00:01:34.5585013               94558    945585013


    Time to insert 30,000 BSON Documents = 1 second

IsRunning Elapsed          ElapsedMilliseconds ElapsedTicks
--------- -------          ------------------- ------------
    False 00:00:01.0931717                1093     10931717
#>