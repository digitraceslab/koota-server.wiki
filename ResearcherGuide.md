
# Roles
The server is defined with different specific roles, which provide fine-grained access control.  All roles are per-group.

* subject: provides data to devices
* researcher: can receive data from the group
* manager: Can add/modify subjects and devices in a group
* admin: Can adjust group settings
* server administrator: 

# Downloading large amounts of data
You can use a web browser like normal.  This usually streams data to a file.  You can also do this directly from the command line by giving your session cookie.  For example, you can do this:

curl --cookie sessionid=YOUR_SESSION_COOKIE -OJ 'https://koota.cs.aalto.fi/PATH_TO_DATA' from the download link.




* Converters are convenient, but there may be some information in the raw data which is not converted for you.  You should check raw data, and then submit improvements.
* The web browser view is just for quickly checking data.  You should download the raw data for analysis.
* The data is *not* necessarily ordered correctly.  Data is ordered by the time the packets came in, but not within packets.  You should always sort data by timestamp before using it.
* Timestamps are unixtime.
* When data is downloaded, it is streamed to the web browser for efficiency.
* Time selection range is not exact.
* Extra URL options
* Sometimes data is corrupt or the converter makes an error.  The server is designed to handle this, but it can't automatically fix everything.  The solution is that it ignores the bad data, but continues.  At the end of processing, it provides a list of the errors and counts.  Someone with access to raw data needs to investigate and see if the converter can be improved, or if data is just bad.  You need to be able to look at the raw data and converter together to do this.
* When downloading the data, it returns all data subject to the start/end time, not just the current page.
* It is very easy to add a new converter, just make a request.  The code of some converters can be seen in kdata/converter.py

Formats:
* CSV: Regular old CSV format.  Easy to use  Note that raw data with newlines in them is not representable as CSV and these CSV files will just be corrupt, with no attempt to notice or fix it.
* JSON: One file with one giant JSON array in it.  You have to figure it out yourself.
* JSON-lines: One file with each line a separate JSON array.
* sqlite: A sqlite dump of the data.  This can be imported directly into sqlite, if that interests you.
* Other: making a converter is very easy, as long as it can be done as an on-line operation (as in, not requiring all data to be loaded at once).  Just make a request.
