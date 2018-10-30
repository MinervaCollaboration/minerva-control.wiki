_Note: This is related to the `master `branch._

Summary of files within the `minerva_class_files/` directory.

**Serial devices**

***Generic***

  - [`com.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/com.ini), Describes the serial ports configuration of different devices : Sensor, Exposure Meter, I2Heater, SpecGauge, CalibFW, IodineStage, FocusStage
  - [`com.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/com.py), Defines a **generic serial communication wrapper** class 'com' class which uses the com.ini configuration file. When run standalone, the script does some non-generic actions ! Does some magic with the exposure meter and the cellHeater, probably test code only.

***Specific***

  - [`CellHeater.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/CellHeater.ini), mostly identical to com.ini (redundant)
  - [`CellHeater.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/CellHeater.py), simple **wrapper around the 'com' class** to get and set the temperature of a given device by sending the 'temps?' and 'tset' command. Uses the com.ini configuration file (not the CellHeater.ini file!). When run standalone, it displays the temperature of the I2Heater (test code).

 - [`atmosGauge.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/atmosGauge.py), simple **wrapper around the 'com' class** to open or close the Atmos Gauge. Uses the com.ini configuration file. When run standalone, opens the atmosGauge (test code).

  - [`vacuumgauge.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/vacuumgauge.py), **wrapper around 'com'** for the specgauge device, **mostly **empty****.

  - [`expmeter.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), simple **wrapper around the 'com' class** which purpose is to log the data from the exposure meter. When ran standalone, connects to the exposure meter and starts logging (test code). 

  - [`stage.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/stage.py), a wrapper on the 'com' class for...wait...**how can this script run at all anyway ?** 

**Dome control**

  - [`aqawan.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/aqawan.ini), defines the domes lists, the IP/port of their software endpoint and which telescope is hosted within each dome.

  - [`aqawan.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/aqawan.py), used to control clamshell Aqawan domes. It acts as a **relay by forwarding specific commands over telnet to the dome's software**. The file defines a single class 'aqawan' which initializes with the configuration file aqawan.ini. Only one instance of this class can control a given dome. Commands are logged to file. Failures are logged to file and sent by email using the custom mail class defined in mail.py

**Power Distribution Units control**

  - [`dynapower.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), configuration file structurally identical to [`adawan.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/) describing the IP/port of the Http interface of the Power Distribution Units, as well as which device (outlets) are plugged onto each respective unit.

  - [`dynapower.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), power switch control class which allows the control (On, Off)of the [DynaPower](http://www.dynapowerusa.com/products/rack-solutions/pdu/) Power Distribution Units **through its Http interface**. When ran standalone, the scripts connects to the D2 device and turns it off (test code). 

**Power Switches control**

  - [`powerswitch.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), configuration file which defines the IP/port of the Http endpoint of each network power switch and which outlet is connected to each.

  - [`powerswitch.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), basic power switch control class which defines a 'powerswitch' class which sends ON or OFF commands to each outlet **via the switch Http endpoint**. Mostly **identical** to the dynapower.py file. When ran standalone, tests the P1 device defined in powerswitch.ini (test code).

**CCD Cameras Control**

  - [`imager.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), configuration file for imager.py. Lists the different imaging cameras, including their specific characteristics
  - [`imager.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), controls the CCD cameras **via MaximDL's ActiveX interface by bridging using the win32com python library**. Defines a single class 'imager', which includes functions to kill and restart MaximDL **(!!)**, and to connect and initialize the cameras.

**Observatory Site & Telescopes**

  - [`site.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), configuration file to define observation sites

  - [`mysite.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), for defining the observing site; implements a 'site' class with some functions to retrieve the weather (hardcoded methods for each site) sunrise/sunset times, moon position and phase and similar...; Also defines the dome opening/closing limits (rain, pressure, wind, dew, temperature, humidity...).  When ran standalone, initializes the site at Mount Hopkins (test code)

  - [`telescope.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), configuration file listing the telescopes and their characteristics, including the IP/port to connect to their software endpoints

**Temperature Sensors**

See [PT100](https://www.picotech.com/library/application-note/pt100-platinum-resistance-thermometers) reference and [programmer's guide]( https://www.picotech.com/download/manuals/USBPT104ProgrammersGuide.pdf).

  - [`PT100.dat`](/T0T4R4/minerva-control/blob/master/minerva_class_files/PT100.dat), contains the lookup table from the programmer's guide for interpolating current temperature to a known value.
  - [`PT100.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/PT100.ini), configuration file which lists each PT100 temperature sensor and where they are placed. Defines also the IP/port of their software interface
  - [`PT100.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/PT100.py), interfaces with the PT100 temperature sensor **via its socket port** defined in the PT100.ini configuration file; defines single class 'PT100' ; Undocumented, contains trial/error code.

**Spectrograph KiwiSpec**

  - [`spectrograph.ini`](/T0T4R4/minerva-control/blob/master/minerva_class_files/spectrograph.ini), configuration file which defines the log file for the spectrograph.
  - [`spectrograph.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/spectrograph.py), defines a single 'spectrograph' class which seems to be for interfacing with the device but in reality performs the workflow of taking exposures which basically means that it builds the FITS file and wrap in it the last image file that have been pushed to the git repository ! Run standalone contains test code. Attention: This is **not** a wrapping class for controlling the spectrograph !!!

  - [`vaccuum.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/vaccuum.py), defines a single class 'vaccuum' which refers to an **unknow module 'convectron'**, missing from this repository. The script seems to **interface with the vacuum via the dynapower PDU** and provides functions to pump/vent the spectrograph.

**Math libraries**

  - [`segments.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/segments.py), !sensitive! lists a number of routines for the line-segment WCS code, which matches starfield images either to each other or to star catalogue.
    - listseg, returns the characteristics of all of the line segments conneting pairs of stars given a list of position/magnitudes of nearest stars
    - matchseg, searches for matches between line segments lists
    - mktestlists, returns fake stars positions/mags, each containing nearest stars within a defined box

  - [`findoffset.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/findoffset.py), undocumented, defines a single function called findoffset() which uses the segments.py file 

  - [`findseries.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/findseries.py), defines few functions where the main one seems to be findseries() which purpose looks like to be searching for a given molecule number within a sequence of FITS image.. Obscure, undocumented... When ran standalone, well, test code...

  - [`get_all_centroids.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/get_all_centroids.py), defines a few functions which main one seems to be centroid_all_blobs(). The usage seems to follow a particular workflow which is undocumented but appears in the main code. When ran standalone, seems to be just testing itself.

  - [`guider.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/), used to be a class but commented. Now three functions and a testing code in main. Reads stars from a FITS file, and returns (using segments.py) for each the vectors to the nearest star of a given magnitude (for guiding purpose).

  - [`util.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/util.py), defines a single function lstsqr() which does a weighted linear least-squares fit (port of IDL code from Eastman's other software DEMONEX)

**Miscellaneous**

  - [`mail.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/mail.py), defines a single function send() to send email to the minerva north team.

  - [`telcom_client.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/telcom_client.py), telcom_server.py, are prototype socket client-server scripts for learning purpose. Totally Irrelevant !

  - [`__init__.py`](/T0T4R4/minerva-control/blob/master/minerva_class_files/__init__.py), a file that should not be there (its empty.)


