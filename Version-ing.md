# Version of File
Versioning in MCRE is done in a rather strange way, why would I say that? Let's find out

## First of all the table involved are as follow
````
Node
Fmedia
Fverinfo
Nodelink
Convqueue
Fmpolicy
````

## Here are the very very simplified process of making a new version of a file currently in system
Prerequisite : There is a file in a system that you want to up version with a new file (currently the system doesn't check whether the new file has the same file name as the current file)

Meaning of Terms I used : 
Current File - The file that is gonna get up version on
New File - The file that is going to replaced current file
Older version - The version that is older than current file

![Versioning Explained](https://drive.google.com/open?id=0B_1GcFqEdoTcaWJlNnJwOHVJb0U)

Process:
New node created->
File copied onto storage folder->
Fmedia created->
Fverinfo created->
Get list of current's file old version->
Unlink older version and re-link them towards new file with new nodelink->
Link current file as child to new file (so now current file is an older version of new file)->
Unlink current file from parent folder(meaning it will not show in the folder directory)->
Unlink child of current file(if there is still any left)->
Update current file's fverinfo verstate to inactive->
Get current file's fmpolicy list and copy it to new file->
New Convqueue created