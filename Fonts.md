# Fonts
## Select Fonts
[fonts.google.com](https://fonts.google.com/)
* A display font for the Logo
* A display font for the Service Mark
* A small cap font for the Service Mark in legal content
* A navigation font for links
* A text font for headings
* A text font for paragraphs and captions
* A text font italics
* A mono-spaced font for code

## Families Selected Dialog Box
### Embed Font
To embed your selected fonts into a webpage, copy this code into the `<head>` of your HTML document.

#### STANDARD 
```
<link href="https://fonts.googleapis.com/css?family=Alegreya+SC:500|Alegreya:400,400i,800|Bungee+Shade|Faster+One|IBM+Plex+Mono:500|Meddon|Overlock+SC" rel="stylesheet">
```
#### @IMPORT
```
<style>
@import url('https://fonts.googleapis.com/css?family=Alegreya+SC:500|Alegreya:400,400i,800|Bungee+Shade|Faster+One|IBM+Plex+Mono:500|Meddon|Overlock+SC');
</style>
```
#### Specify in CSS
Use the following CSS rules to specify these families:
```
font-family: 'IBM Plex Mono', monospace;
font-family: 'Alegreya', serif;
font-family: 'Alegreya SC', serif;
font-family: 'Bungee Shade', cursive;
font-family: 'Faster One', cursive;
font-family: 'Overlock SC', cursive;
font-family: 'Meddon', cursive;
```
For examples of how fonts can be added to web pages, see [Get Started with the Google Fonts API](https://developers.google.com/fonts/docs/getting_started).
## Apply fonts in a demo page
Note that we are loading 9 fonts, this will look great but it will also be very slow.