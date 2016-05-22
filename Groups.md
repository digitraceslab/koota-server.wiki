# Concept

Subjects can be arranged into groups to facilitate things such as research studies.  Data from these groups can be downloaded in bulk.   A group provides these properties:
* Data can be downloaded in bulk.
* Devices can be made available for only certain groups.

# Joining a group  (as a user)
Go to /group/.  You can enter an invite code which is provided by the administrator.  Confirm the addition twice (this is so that you can confirm the actual group name again).

# Researcher access
Go to /group/GroupShortName.  You will be be presented with some basic information about the group, and have an option to view and download the data in various formats.  For most of these options, see the [user guide](UserGuide).  You can't page forward and backwards through group data.  The web page view shows a few lines from each user.

# Adding and configuration
Groups must be added through the admin interface, and you must be a server (django) admin to do this.

There is an option to define a Python class which is the group manager.  Various properties can be defined on this class to adjust the low-level behavior.  Currently, this takes the place of advanced database-level configuration.  See kdata/group.py for examples.

