# What is an Advise?
Piller allows you to show some things that you want share inside your theme , like others application or theme.<br>
This help your users to discover your work

# How declare an Advise
Piller use xml to declare advise and provide some tags that you must use <br>
Go to /assets/Advise.xml

### Available Tags
* Name : Declare the theme name 
* Package : Declare the package name of theme
* Motto :  A simple description of your advise ( will be showed on card )
* Background Color : Declare the background color of card that show this advise
* Background Image : Declare the background image of cad that show this advise 

### Example

`<Theme>`<br>
        `<Name>Lin Family</Name>`<br>
        `<Motto>Giulio Fagioli</Motto>`<br>
        `<Package>me.giuliofagioli.linFamily</Package>`<br>
        `<BackgroundColor>#009688</BackgroundColor>`<br>
`</Theme>`

### Remember
* If you don't declare the background color and image the background of the card will be White
* If you don't declare the background image but you declare the color, piller use the background color
* If you don't declare the background color but you declare the image , piller use the image
* If you declare both piller use image
* The first line of Themes.xml must be <Themes> and the last must be </Themes>
* Each theme has as a first line <Theme> and as last </Theme>