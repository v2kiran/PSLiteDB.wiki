## Create a LiteDb Database that is password protected.
```powershell
# you will be prompted for a credential. The username does not matter, only the password field is used to 
# secure the database.
New-LiteDBDatabase -Path C:\temp\LiteDB\passDatabase.db -Credential (Get-Credential)

# Lets try to open the db without providing the password
Open-LiteDBConnection C:\temp\LiteDB\passDatabase.db
Error: Invalid database password.

# Open the db with the password
Open-LiteDBConnection C:\temp\LiteDB\passDatabase.db -Credential (Get-Credential)

Database    : C:\temp\LiteDB\passDatabase.db
Log         : LiteDB.Logger
Mapper      : LiteDB.BsonMapper
Engine      : LiteDB.LiteEngine
FileStorage : LiteDB.LiteStorage


