# What is a Changelog?
Piller allows you to show what is changed in the last version of application , changelogs is very important.
Piller show all changelog you decleare and sort it automatically by number version tag.  

# How declare an Changelog
Piller use xml to declare changelog and provide some tags that you must use <br>
Go to /assets/Changelogs.xml

### Available Tags
* Version Name: Declare the version name of app (can be string , number or both)
* Version Code: Declare the version code of app (will be used for sort , must be **Integer** )
* Description:  A simple description of what is changed in the related release
* Date : Show the date of release ( isn't use to sort )

### Example
`<Change>`<br>
        `<VersionName>1</VersionName>`<br>
        `<VersionCode>1</VersionCode>`<br>
        `<Description>First Release of piller 2.0</Description>`<br>
        `<Date>18/01/16</Date>`<br>
`</Change>`

### Remember
* The first line of Changelogs.xml must be <Changelogs> and the last must be </Changelogs>
* Each changelog has as a first line <Change> and as last </Change>