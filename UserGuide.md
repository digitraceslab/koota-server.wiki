This is the User Guide for the koota-server system.  You can use this guide to learn what is the koota-server system, what data does it collect, how to make an account, and what to do to begin collecting your data.  The server is under active development, so please report problems and send suggestions using the GitHub Issues tab.

There are several modes of operation.  One is "independent", where a person manages their own data collection and uses their own data.  The other is in a study, where the user is part of a research study and some other researchers can access the data which is specified by the study.  This page describes the independent case, but most principles also apply to the centrally managed operation. Both modes can exist at the same time.

# General idea
Koota is a server that allows you to collect data from different devices, such as android phones, iphones, digital surveys, and bed sensors. You can have as many devices as you want to generate data. Koota gathers all the data in one place, facilitating the analysis.

Once you add a device, it sends data to the server, which stores it sorted by user and by device.  Then, you can download it for analysis after you log in to your user account.  However, raw data is rather messy and requires a lot of work to get it into a more convenient form. So, the server provides various converters (pre-processers) which convert raw data to an easy-to-analyze-form, such as CSV.  These converters depend on the type of device it is, and have to be written for each individual analysis.  They also manage privacy, and serve to filter the data available in studies.

# Privacy

The data is privacy-sensitive.  Therefore, data is treated with care. Each person decides what to share and by setting up a device.  Data is not shared with anyone unless you are part of a study.  You can see the studies you are a part of.

If you are not part of a study group, the data can only be seen by you. However, if you are part of one or more study groups, the group researchers of that group can have access to the anonymized version of the data. In this case, the data and anonymization is defined by each group and by signing up to the group, you accept its terms and conditions. Each group has its own level of limitation to the data that has been shared. In addition, the converters also provide a way to limit the data that can be seen by others.  For example, if you are in a group for a study on bed sensors, the researchers can only extract the data relevant to that study in a processed, anonymized form; they cannot extract information about other devices that you have set up.

The [[PrivacyPolicy]] defines the default service and privacy terms for the independent case.

In general,
* You have the right to examine your own data on the server, download it, and do your own analysis.  There is no secret data. The management of these data is your own responsibility.
* You may be enrolled in different "research project groups".  A group has its own research goals and privacy procedures, which you will approve separately when you enroll.
* Researchers and the data controllers do *not* have the right to examine raw data, or any data until you have agreed separately.

# Sign up
To begin, go to [[https://koota.cs.aalto.fi/]] and make two accounts account:
- One anonymous account.  Use a username which means nothing.  The registration page lists a suggestion.  Use a fake email address, such as $username@example.com.
- One real account, for researcher data sharing.

You should always use the anonymous account for collecting data, and the real account for researcher purposes (getting data from the whole group).

Once you log in, you can go to your device list.  From here, you can add devices and view device info/config instructions.

# Devices
A "device" represents one type of input data source, for example an app that records phone activity.  Your account can have multiple devices of the same or different type linked to it.  You add a device to the system, configure the physical device to send data, and then the server collects data.  You can look at the device on the server, see how much data has been collected, and access that data.  If you are involved in research studies, researches will  be able to access this data without any personally identifying information.  This is handled through the converter layer.

In the device list page, there is a "create device" link.  If you go there, you can **create a new device** and specify the following options:
* Name: something useful for you
* Device type: The type of data it is.  Must be set correctly
* Usage: Set to "primary personal device" if the data belongs to you as a person.  It is OK to have multiple primary devices of the same type.  (For example, if you have a phone that is yours, and a tablet that is yours, and the data of both fully represents you).  Secondary device would mean that that the data represents you, but you are not the only user of the device (shared phone/tablet, for example) or the data is much less important.  "Test device" is obvious, and "other" could be used for anything else. 

Right now, the following devices are available:
* [[PurpleRobot]] - an android application available on Google Play.  Install it and follow the instructions on the  config screen of the device.  This app is a bit hard to configure, since everything must be done manually.
* [[MurataBSN]] (bed sensor node) - a device which you attach to your bed, which can monitor the times you sleep.
* [[iOS]] - our own apple application (not ready yet)
* Android - our own android application (not ready yet)
* [[FunfJournal]] - (Android) The application Funf Journal on the Google Play store.  This is under development.  Could be applicable to other Funf apps (it is a general framework).
* [[WebSurveys]] - Digital survey version of PHQ9, GAD7, PSS, CFQ, and sleep patterns.

Devices we may add in the future:
* Capture of data (via APIs) from other web services
* Fitness trackers

You may create as many devices as you would like.  For example, if you have multiple Android devices, you should create multiple virtual devices on the server.  Also, you may create extra server devices if you would like to logically separate the data from the same physical device - just re-configure it.  For example, you can create an initial sleep sensor device while you are testing it, then another one once your primary research begins and you have decided on your final settings.  If you moved your sleep sensor to different positions on the bed, that could also be different devices.  Just think about what will make your analysis easiest in the future.  **If you are involved in a research study, they will have details about your devices**.

Once you link the device, you should see data points being collected.  You should verify this by seeing the most recent packet arrivals.

# Viewing data
Go to the device info page, and you see some basic info, including the most recent raw data.  At the bottom, there are various converters.  Each of these converters reprocesses the raw data into tabular data, which can be downloaded as CSV, json, and in the future other formats.  These exist for two reasons: (1) convenience, so that you don't have to do basic reprocessing yourself, and (2) to preserve privacy.  Researchers don't get access to raw data, only "privacy-preserving" data that comes through a converter.

The json-lines format has one line (\n separated) per table row in json format (for line-by-line analysis).  If you need other converters or download formats, please request it using the issue tab in GitHub or email *    *. The code of some converters can be seen in kdata/converter.py

* Converters are convenient, but there may be some information in the raw data which is not converted for you.  You should check raw data, and then submit improvements.
* The web browser view is just for quickly checking data.  You should download the raw data for analysis use.
* Download is available in CSV and json formats.  Note that some raw data (with newlines in it) may not be representable as CSV and these CSV files will just be corrupt, with no attempt to notice or fix it.
* When downloading as CSV/JSON, it returns all data subject to the start/end time, not just the current page.
* The data is *not* necessarily ordered correctly.  Data is ordered by the time the packets came in, but not within packets.  You should always sort data by timestamp before using it.  (the server doesn't yet try to sort huge amounts of data).
* Timestamps are unixtime.
* When data is downloaded, it is streamed to the web browser for efficiency.
* Sometimes data is corrupt or the converter makes an error.  The server is designed to handle this, but it can't automatically fix everything.  The solution is that it ignores the bad data, but continues.  At the end of processing, it provides a list of the errors and counts.  Someone with access to raw data needs to investigate and see if the converter can be improved, or if data is just bad.  You need to be able to look at the raw data and converter together to do this.


# Feedback

If you have questions regarding the system, please email them to *   *. If you want to discuss ideas on how to improve the system, please contact *   *. 