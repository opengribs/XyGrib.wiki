## Download and Install
Installation packages for your system can be found in the [Releases Section](https://github.com/opengribs/XyGrib/releases) for XyGrib on Github

For installation help please see the [Installer Framework page](Installer-Framework).

***

## Setting some options
Open the "Options->Units menu selection.

![Setting Options](https://opengribs.org/images/wiki/quickstart_01.jpg)

This brings up the Units Dialog. in the Units Dialog set the settings appropriate for you.
Choose local time (which is taken from the computer system) or UTC or an appropriate time zone.

![Units Dialog](https://opengribs.org/images/wiki/quickstart_02.jpg) 

***

## Opening an existing Grib file
Use the “File->Open” menu option or use the "File Open icon", second on the left of the toolbar
Once the grib file is opened the program may zoom to the file coverage (set or unset this action in “Earth” menu).
You can go to the Grib area by clicking on the 3rd magnifying glass or by pressing  Ctrl-z.

![Open a Grib file](https://opengribs.org/images/wiki/quickstart_03.jpg)

XyGrib with an OpenSkiron.org Grib file of 4km resolution for Plymouth

![XyGrib displaying a Grib file](https://opengribs.org/images/wiki/quickstart_04.jpg)

***

## Internal download of Grib files from the openGrib's Grib Server

If you wish to view the forecast from global models you can use the internal download facility in XyGrib.
First set select your requested area on the map by dragging the cursor. Then to get the download dialog click the globe in the toolbar or go to the “File->Download GRIB” menu.

![Grib download dialog](https://opengribs.org/images/wiki/quickstart_21.jpg)

The choice of models and parameters is set on the dialog. Note that there is a tab for surface atmospheric data, a tab for altitude data and a tab for wave data.

The grib will download, request to be saved and will finally open.

![Altitude choices tab](https://opengribs.org/images/wiki/quickstart_22.jpg)

The altitude tab is shown above and the wave tab is shown below. **Please note that the grib server may take several minutes to prepare requests with altitude data**.

![Wave choices tab](https://opengribs.org/images/wiki/quickstart_23.jpg)

***

## To change the forecast time
To scroll through or set the forecast time you can use the Date/Time selector or use the two blue arrows directly to the right of the selector.

![Date-Time selector](https://opengribs.org/images/wiki/quickstart_06.jpg)

Alternately, you can drag the time indicator at the bottom of the window.

![Time indicator bar](https://opengribs.org/images/wiki/quickstart_07.jpg)

***

## Setting the characteristics of the atmospheric data display
The overlay colors, arrows, numbers that are displayed can be controlled in the “Weather Map” menu.

More options exist in the “Weather Map -> Options menu”

![Weather display options menu](https://opengribs.org/images/wiki/quickstart_08.jpg)

***

## Setting the characteristics of the sea data display
Sea overlay colors and wave arrows are found in the “Sea” menu and sub-menus.

Display of currents is also found in this section.

![Sea display options menu](https://opengribs.org/images/wiki/quickstart_09.jpg)

***

## Opening a Meteotable for a point

Simply right-click at any point in the map and the Meteotable will open

![Opening a Meteotable](https://opengribs.org/images/wiki/quickstart_10.jpg)

In the resulting meteotable use the options button to organize what you wish to display including waves and currents. You might wish to set 100% clouds as 'dark'.

![Meteotable](https://opengribs.org/images/wiki/quickstart_11.jpg)

***

## Setting isoline characteristics

The "Isolines" menu can be used to set which isolines are displayed and it is possible to change settings for isolines.

The following image shows isobars set to 2 mb spacing with labels.

![Isobar display](https://opengribs.org/images/wiki/quickstart_12.jpg)

***

## Setting map resolution and adding high resolution maps

Map resolution can be selected from the "Earth->Map Quality" menu selection.

If the optional high resolution maps have not been installed resolutions 4 and 5 will not be available.

![Selecting Map Resolution](https://opengribs.org/images/wiki/quickstart_13.jpg)

To add high resolution maps use the XyGrib Maintenance Tool which can be started from the help menu or alternately from your system Start/Launch or whatever system/

![Starting the maintenance tool](https://opengribs.org/images/wiki/quickstart_14.jpg)

In the maintenance tool select Add/Remove components...

![Add or remove](https://opengribs.org/images/wiki/quickstart_15.jpg)

... and then select the optional high resolution maps for download and installation

![Select optional maps](https://opengribs.org/images/wiki/quickstart_16.jpg)

After installation of maps finishes, restart XyGrib and then resolutions 4 and 5 will be available. Resulting details of coastlines can be seen

![](https://opengribs.org/images/wiki/quickstart_17.jpg)

***

## Setting and keeping Points of Interest

Points of interest provide a hot spot for opening a meteotable that details weather on a timeline for that point.

![Creating a point of interest](https://opengribs.org/images/wiki/quickstart_18.jpg)

To create a point of interest right click on the map and this dialog will open. In it you can set a name for the point of interest and also manually set the exact geographic coordinates.  

![Editing a point of interes](https://opengribs.org/images/wiki/quickstart_19.jpg)

Points of interest can be turned on or off via the “Earth” menu selection. They can also be edited by right clicking on them. Points of interest are saved automatically and will reappear on future use of XyGrib

![A point of interest](https://opengribs.org/images/wiki/quickstart_20.jpg)

***

## Weather Data Board

The weather data board on the left of the application window shows the meteorological values of each parameter at the cursor location

![Weather Data Board](https://opengribs.org/images/wiki/quickstart_24.jpg)

***

## Creating Skew-T Diagrams

Altitude thermodynamic profile and stability can be shown by creating Skew-T diagrams for any point in the forecast area. This is conditional on having downloaded sufficient altitude data. (The altitude tab includes a selection box for Skew-T which will automatically include required data in the downloaded Grib file)

To start, right click on the desired point with the desired time set and choose Skew-T Diagram.

![Creating a Skew-T Diagram](https://opengribs.org/images/wiki/quickstart_27.jpg)

Below is the resulting window with the Skew-T diagram. There is a save button to save as an image. Calculations and data can also be exported to a spreadsheet file

![Skew-T Window](https://opengribs.org/images/wiki/quickstart_28.jpg)

***

## Creating Animations and Series of Images

Animations of loaded Grib data in the current display settings can be created by clicking on the rocket icon in the toolbar or by selecting "File->Create Animation" in the menu.

The resulting dialog can replay the animation at adjustable speeds and the series of images can be saved by hitting the save button. This is useful for publishing visualizations.

![Animation Window](https://opengribs.org/images/wiki/quickstart_29.jpg)



