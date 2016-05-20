This is the user guide for the koota-server system.  One can use this page to learn how to make an account and begin collecting your data.  The server is under active development, so please report problems and send suggestions.

There are several modes of operation.  One is unmanaged, where a person manages their own data collection.  The other is centrally managed, which is like in a research study.  This page describes the self-managed mode, but most principles also apply to the centrally managed operation.  (Both modes can exist at the same time)

# General idea
You have many devices that generate data.  To analyze it, you would like for it to be all in one place.  Each of these devices sends data to the server, which stores it sorted by user and by device.  Then, you can download it for analysis after you log in to your user account.  However, raw data is rather messy and requires a lot of work to get it into a more convenient form. So, the server provides various converters/pre-processers (the terminology is not yet fixed) which convert raw data to an easy-to-analyze-form, such as CSV.  These converters depend on the type of device it is, and have to be written for each individual analysis.

# Privacy

The data is privacy-sensitive.  Data is treated with care.  The converters also provide a way to limit the data that can be seen by others.  For example, if you are in a group for a study, the researchers can only extract the data relevant to that study in a processed, anonymized form.

In general,
* You have the right to examine your own data on the server, download it, and do your own analysis.  There is no secret data.  See [[PrivacyPolicy]].
* You may be enrolled in different "research project groups".  A group has its own research goals and privacy procedures, which you will approve separately when you enroll.
* Researchers and the data controllers do *not* have the right to examine raw data, or any data without a purpose.

# Sign up
To begin, go to [[https://koota.cs.aalto.fi/]] and make an account.  Note that account emails are not functioning yet (but enter one anyway).  You have a full right to enter anonymous information when creating an account, but that will make it hard to help you.

Once you log in, you  can go to your device list.  From here, you can add devices and view device info/config instructions.

# Devices
A "device" represents one type of input data source, for example an app that records phone activity.  Your account can have multiple devices of the same or different type linked to it.  You add a device to the system, configure the physical device to send data, and then the server collects data.  You can look at the device on the server, see how much data has been collected, and access that data.  If you are involved in research studies, researches will  be able to access this data without any personally identifying information.  This is handled through the converter layer.

Right now, the following devices are available:
* [[PurpleRobot]] - an android application available on Google Play.  Install it.  A bit hard to configure, since everything must be done manually.
* [[MurataBSN]] (bed sensor node) - an device which you attach to your bed, which can monitor the times you sleep.
* iOS - our own apple application (not ready yet)
* Android - our own android application (not ready yet)

Devices we may add in the future:
* Surveys (either web based within koota, or via other apps)
* Capture of data (via APIs) from other web surveys
* Fitness trackers

You may create as many devices as you would like.  For example, if you have multiple Android devices, you should create multiple virtual devices on the server.  Also, you may create extra server devices if you would like to logically separate the data from the same physical device - just re-configure it.  For example, you can create an initial sleep sensor device while you are testing it, then another one once your primary research begins and you have decided on your final settings.  If you moved your sleep sensor to different positions on the bed, that could also be different devices.  Just think about what will make your analysis easiest in the future.

Once you link the device, you should see data points being collected.

# Viewing data
Go to the device info page, and you see some basic info, including the most recent raw data.  At the bottom, there are various converters.  Each of these converters reprocesses the raw data into tabular data, which can be downloaded as CSV, json, and in the future other formats.  If you have a request for other converters or download formats, please let me know.  The code of converters can be seen in kdata/converter.py

* Converters are convenient, but there may be some information in the raw data which is not converted for you.  You should check raw data, and then submit improvements.
* The web browser view is just for quickly checking data.  You should download the raw data for analysis use.
* Download is available in CSV and json formats.  Note that some raw data (with newlines in it) may not be representable as CSV and these CSV files will just be corrupt, with no attempt to notice or fix it.
* When downloading as CSV/JSON, all data subject to the date limits, not just the current page, is downloaded.
* The data is *not* necessarily ordered correctly.  Data is ordered by the time the packets came in, but not within packets.  You should always sort data by timestamp before using it.
* Times are in unixtime.

# Analysis hints

