# Data access

## Basic principles
* The web browser view is just for quickly checking data.  You should download the raw data for analysis.
* Data is stored raw, in the order it is uploaded, indexed by the time it is uploaded.  This allows the server to be very simple and to scale better, but makes some quirks when you are viewing and analyzing the data.
* The data is *not* necessarily ordered correctly.  Data is ordered by the time it was uploaded, but this doesn't mean packets were uploaded in the right order, or that data is ordered correctly within the packets.  You should always sort data by timestamp before using it.
* The time selection range is not exact.  The reason for this is the batch nature of the system: we store raw data, not processed data.  Thus, all data is indexed by *when it is received*, not when the data was created on the device.  Usually this is not too far apart.  (also, data is stored by the received packets, which can cover multiple time points).  You should download data from a range a little bit after your intended stop time, and then filter it later, or accept that time selection is not exast.


## Extracting data
* Timestamps are unixtime.  You can easily find what this means, and ways to convert it.  From a linux command line: `date -d @NNNNNNNNNN`.  There are also online converters.
* Extra URL options: There are some undocumented URL options.  If you add `&textdate=1`, the downloaded files will have a human-readable date instead of unixtime (note: timezone is not defined but should be server time `Europe/Helsinki`).  If you add `&perpage=N`, you can adjust the number of items per page in the web version.  The maximum is 100
* When data is downloaded, it is streamed to the web browser for efficiency.  This can possibly lead to some problems should the server fail during the download.  Pay attention to it.  Extra error handling will be added later.  If you need more data than you can download at once, download is several chunks, with different time ranges.


## Converters
"Converters" are the code that converts from raw data to useful tabular data.  It is what you download most of the time.  They are not magic: they are just some code, and can be imperfect and improved upon.  You can also suggest new ones.   Each converter takes one data source in and returns one aspect of the data.  A person has access to all converters (as well as raw data, which is its own simple converter) for their own devices, but studies limit the allowed converters.

* Converters are convenient, but there may be some information in the raw data which is not converted for you.  You should check raw data sometimes and see what else you may need from it.
* Converters can preserve privacy.  For example, one of our location converters does not actually return locations, but only total distance moved and radius of gyration.  Think about what else you need.
* Error handling: Sometimes data is corrupt or has an unexpected form, and the converter generates an error.  There are two options: fail completely, or keep going and ignore that data.  Koota generally does the second one.  At the end of processing, it provides a list of the errors and how many times they occurred.  This can cause your analysis to fail because your code doesn't process the errors.  This is intentional: "errors should never pass silently, unless explicitly silenced".  You need to decide what to do yourself.
 * Generally, if it happens only a few times, you would ignore it.  You are missing some data packets, but not a big deal.  Remember to consider this in your analysis.
 * Better: Someone with access to raw data needs to investigate and see if the converter can be improved to handle the unexpected data, or if data is just bad and actually should be ignored.  You can check your own raw data to see, otherwise you need to talk to the server administrator.
* When downloading the data, it returns all data subject to the start/end time, not just the current web page you see.



## Download formats
* CSV: Regular old CSV format.  Easy to use  Note that raw data with newlines in them is not representable as CSV and these CSV files will just be corrupt, with no attempt to notice or fix it.
* JSON: One file with one giant JSON array in it.  You have to figure it out yourself.
* JSON-lines: One file with each line a separate JSON array.
* sqlite: A sqlite dump of the data.  This can be imported directly into sqlite, if that interests you.  If you know SQL, this can make some initial filtering, exploration, and processing faster.
* Other: making a new download format is very easy as long as it can be done as an on-line operation (as in, not requiring all data to be loaded at once).  Just make a request to us and specify the format you want.


## Using, testing, and writing converters yourself
* It is very easy to add a new converter, just make a request.  The code of some converters can be seen in `kdata/converter.py`
* The top of this file also provides some basic instructions for running converters on your own data that you have downloaded.  You can use this for testing and development.


## Downloading large amounts of data
### Web browser
You can use a web browser like normal.  This usually streams data to a file.  It will take some time for it to all come.  Don't give up, but make sure that the data is complete!

### Command line
Currently, if you take your session cookie, you can use command line tools to get data.  Remember to keep the session cookie safe.  It is good to log out when you are done to prevent this from being a security risk
```
curl --cookie sessionid=YOUR_SESSION_COOKIE -OJ 'https://koota.cs.aalto.fi/PATH_TO_DATA' from the download link.
```
This also doesn't have error checking.  There will be an improved downloader script in the future.


# Server Roles
The server is defined with different specific roles, which provide fine-grained access control.  All roles are per-group.

* subject: provides data to devices
* Study (group) specific roles:
  * researcher: can receive data from the group
  * manager: Can add/modify subjects and devices in a group
  * admin: Can adjust the group settings
* server administrator: raw server access.  Highest level of confidentiality agreement, and does not use this for data access.

# Studies
A study links different subjects to the researchers who can access their data.  Studies are usually called groups, see the [[Groups]] page for more information.
