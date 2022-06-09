## File Management
* **project.seyr** - An XML file responsible for feature and pattern following parameter storage
* **SEYRreport.txt** - Streaming output for SEYR data
* **SEYRdebug.txt** - Streaming output for debug data to help improve SEYR or better understand the report
* **#.seyrup** - A compressed package composing of the above files whose name increments as files are created. These files are used for parsing by XferSuite. In a pinch, it can be uncompressed using [7-Zip](https://www.7-zip.org/) or by changing the file extension to .zip and using the default extraction method.
* **Images directory** - A place for the host program to save images if requested

## Viewer
All images processed by SEYR are displayed in the Viewer.

Each time the project is validated, the Viewer locks into the top corner of the screen.

Some debug messages are reported to the banner at the bottom of the Viewer.

There are 3 possible states for the viewer:

[[https://github.com/bradmartin333/SEYR/blob/main/Docs/SEYRstates.png]]

## Composing a Project

[[https://github.com/bradmartin333/SEYR/blob/main/Docs/Composer/A.PNG]]

[[https://github.com/bradmartin333/SEYR/blob/main/Docs/Composer/B.PNG]]

[[https://github.com/bradmartin333/SEYR/blob/main/Docs/Composer/C.PNG]]

## Stamp Inspection

[[https://github.com/bradmartin333/SEYR/blob/main/Docs/Stamp/A.PNG]]

[[https://github.com/bradmartin333/SEYR/blob/main/Docs/Stamp/B.PNG]]

[[https://github.com/bradmartin333/SEYR/blob/main/Docs/Stamp/C.PNG]]

## Other Resources
[Grid Maker](https://github.com/bradmartin333/GridMaker)

[XferSuite Parsing](https://github.com/bradmartin333/XferSuite/wiki/SEYR-Parser)