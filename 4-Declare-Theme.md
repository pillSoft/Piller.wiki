# How Declare themes in Piller
Piller use xml to declare themes and provide some tags that you must use
<br>
Go to /assets/Themes.xml

### Available Tags
* Name : Declare the theme name 
* Package : Declare the package name of theme
* Type : Declare the type of theme ( available Cm or Rro ) ( you can write "cm" "cM" "CM" "Cm" )
* Color : Declare the primary color of theme and the color of card that represent your theme in the list
* Dark Color : Declare the dark color of theme
* Accent Color : Declare the accent color of theme
* Highlighted Color : Declare the highlighted color of theme ( will be used for some graphic element inside ThemeActivity )
* Motto :  A simple description of your theme ( will be showed on card )

### Example

`<Theme>`<br>
	`<Name>Lin Purple</Name>`<br>
	`<Package>me.giuliofagioli.linPurple</Package>`<br>
	`<Type>Cm</Type>`<br>
	`<Color>#673AB7</Color>`<br>
	`<DarkColor>#4527A0</DarkColor>`<br>
	`<AccentColor>#9C27B0</AccentColor>`<br>
	`<HighlightedColor>#673AB7</HighlightedColor>`<br>
	`<Motto>Simply,Clean and Awesome! Teal!</Motto>`<br>
`</Theme>`

### Remember 
* The first line of Themes.xml must be <Themes> and the last must be </Themes>
* Each theme has as a first line <Theme> and as last </Theme>