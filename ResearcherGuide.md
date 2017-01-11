# Data access

## Basic principles
* The web browser view is just for quickly checking data.  You should download the raw data for analysis.
* The data is *not* necessarily ordered correctly.  Data is ordered by the time the packets came in, but not within packets.  You should always sort data by timestamp before using it.
* The time selection range is not exact.  The reason for this is the batch nature of the system: we store raw data, not processed data.  Also, Koota is designed to be able to use large-scale databases with limited options.  Thus, all data is indexed by *when it is received*, not when the data was created.  Usually this is not too far apart.  (also, data is stored by the received packets, which can cover multiple time points).  You should download data from a range a little bit after your intended stop time, and then filter it later.


## Extracting data
* Timestamps are unixtime.  You can easily find what this means, and 
* Extra URL options: There are some undocumented URL options.  If you add &textdate=1, the downloaded files will have a human-readable date instead of unixtime.  If you add &perpage=N, you can adjust the number of items per page in the web version.  The maximum is 100
* When data is downloaded, it is streamed to the web browser for efficiency.


## Converters


* Converters are convenient, but there may be some information in the raw data which is not converted for you.  You should check raw data, and then submit improvements.
* Error handling: Sometimes data is corrupt, has an unexpected form, or the converter makes an error.  The server is designed to handle this, but it can't automatically fix everything.  The solution is that it ignores the bad data, but continues.  At the end of processing, it provides a list of the errors and counts.  Someone with access to raw data needs to investigate and see if the converter can be improved, or if data is just bad.  You need to be able to look at the raw data and converter together to do this.
* When downloading the data, it returns all data subject to the start/end time, not just the current page.



## Download formats
* CSV: Regular old CSV format.  Easy to use  Note that raw data with newlines in them is not representable as CSV and these CSV files will just be corrupt, with no attempt to notice or fix it.
* JSON: One file with one giant JSON array in it.  You have to figure it out yourself.
* JSON-lines: One file with each line a separate JSON array.
* sqlite: A sqlite dump of the data.  This can be imported directly into sqlite, if that interests you.
* Other: making a converter is very easy, as long as it can be done as an on-line operation (as in, not requiring all data to be loaded at once).  Just make a request.



## Using, testing, and writing converters yourself
* It is very easy to add a new converter, just make a request.  The code of some converters can be seen in kdata/converter.py
* This file provides some basic instructions for using it yourself.



## Downloading large amounts of data
### Web browser
You can use a web browser like normal.  This usually streams data to a file.  It will take some time for it to all come.

### Command line
Currently, if you take your session cookie, you can use command line tools to get data.  Remember to keep the session cookie safe.  It is good to log out when you are done to prevent this from being exploited.  We will have a better way to do this in the future.
```
curl --cookie sessionid=YOUR_SESSION_COOKIE -OJ 'https://koota.cs.aalto.fi/PATH_TO_DATA' from the download link.
```


# Server Roles
The server is defined with different specific roles, which provide fine-grained access control.  All roles are per-group.

* subject: provides data to devices
* researcher: can receive data from the group
* manager: Can add/modify subjects and devices in a group
* admin: Can adjust group settings
* server administrator: 


