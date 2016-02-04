This is the user guide for the koota-server system.  One can use this page to learn how to make an account and begin collecting your data.

# Privacy

This project is privacy-sensitive.  Procedures are still being created, but for now we can say.
* You have the right to examine your own data on the server, download it, and do your own analysis.  There is no secret data.
* You may be enrolled in different "research project groups".  A group has its own research goals and privacy procedures, which you will approve separately when you enroll.
* Everyone is in the "default group", which provides you the right in the first point above.  See [[PrivacyPolicy]].

# Enrollment
To begin, go to [[https://koota.cs.aalto.fi/]] and make an account.  Note that account emails are not functioning yet.  Once you log in, there is a link for "device list".  Go there, and you can create new devices (which really just prepares the server to receive data from that device, once you configure it separately).  When you go to that device's config page, it will explain how to link it.

# Devices
Right now, the following devices are available:
* Purple Robot - an android application available on Google Play.  Install it.  A bit hard to configure, since everything must be done manually.
* Murata BSN (bed sensor node) - an device which you attach to your bed, which can monitor the times you sleep.
* iOS - our own apple application (not ready yet)
* Android - our own android application (not ready yet)

You may create as many devices as you would like.  If you would like to keep some data separate, create a new device on the server and like to that.  For example, each phone you have should be a different device on the server.  If you try out the sensors in multiple positions, that can be done by different devices on the server.  

Once you link the device, you should see data points being collected. 

# Viewing data
Go to the device info page, and you see some basic info, including the most recent raw data.  At the bottom, there are various converters.  Each of these converters reprocesses the raw data into tabular data, which can be downloaded as CSV, json, and in the future other formats.  If you have a request for other converters or download formats, please let me know.  Converters can be seen in kdata/converter.py

