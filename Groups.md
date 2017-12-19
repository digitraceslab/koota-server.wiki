# Concept

Subjects can be arranged into groups to facilitate things such as research studies.  Groups and users are related by a "many to many" relationship, so a user can be in zero, one, or many different groups to provide a lot of flexibility.  Data from these groups can be downloaded in bulk.   A group provides these properties:
* Data can be downloaded in bulk.
* Devices can be made available for only certain groups.
* A start and end date (only data received during this period is usable by the group)
* Access control system for researchers who are part of a study:
  * researcher - can download data only
  * manager - can add, remove, and configure users
  * administrator - can configure the study settings
  * Each of these can be toggled independently, but the controls are a bit unintuitive.

# Joining a group  (as a user)
Go to /group/.  You can enter an invite code which is provided by the administrator.  Confirm the addition twice (this is so that you can confirm the actual group name again).

# Researcher access
Go to /group/GroupShortName.  You will be be presented with some basic information about the group, and have an option to view and download the data in various formats.  For most of these options, see the [user guide](UserGuide).  You can't page forward and backwards through group data.  The web page view shows a few lines from each user.

# Admin access
The admin has rights to change configurations for all the subjects of the group at once. If you are an admin, the button "Configure this group" will be available in the Group screen

# Adding and configuration
Groups must be added through the admin interface, and you must be a server (django) admin to do this.

There is an option to define a Python class which is the group manager.  Various properties can be defined on this class to adjust the low-level behavior.  Currently, this takes the place of advanced database-level configuration.  See kdata/group.py for examples.

A group admin can also do text-based configuration via the koota web interface.

# Adding users
As a researcher or an admin, you can create users to the group. To do so, click on the “Add user to this group” Then, add the name of the user and click “Create user” and then “return”. The new user should be listed under Group Users. 

# Group Users
The full list of subjects can be found under Group Users. There are three buttons for each user:
- Subject data info, which displays the converters available for that particular subject. You can see the data for only that subject, by clicking in the converters.
- Create device for subject, allows creating a new device for data collection for that particular subject.
- Config, displays the configuration page for each device of that subject. Usually, this is where all the information is gathered for sending instructions to the subjects to set up the devices (QR code, device ID, etc.)

In addition, there is a symbol at the end of each device. The dot means data is being collected; a circle with a dot in the middle means that data collection has been recently interrupted; and a red circle with an x means that data is no longer being collected. 