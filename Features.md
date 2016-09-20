# Server

| Item | Status | Notes
| --- | ---| ---|
| User registration | done |
| User joining groups | done | via code, can be anonymous
| User device management | done | 
| Multiple devices per user | done | primary, secondary, test, other
| Study subject | done | Users can be subjects of zero, one, or multiple studies
| Study researchers | done | Users can be researchers of one or more studies
| Anonymous studies | done | Subjects can be anonymous from researchers, including even the knowledge of being in a study or not
| Researchers manage subjects | done | Add subjects, or adjust subject's device settings
| Fine-grained permission system | done | Levels: server admin, study admin, study manager, study researcher, user
| Raw data storage | done |
| Two-factor authentication | done | Study data download can require 2-factor authentication
| Review by CS-IT | done | CSIT has reviewed framework and given basic approval
| Review by RIS | done | Framework discussed with Research and Innovation Services (legal) to ensure privacy laws satisfied
| Fine-grained anonymization | done | Data protected by processing through arbitrary converter functions before data removed.
| Advanced analytics | out of scope | Not a current goal of this system, analysis is done after data exporting

# AWARE (android)
AWARE is our current Android app.  It is produced by researchers at the University of Oulu, with modifications by us.

| Feature | status | notes |
|---|---|---|
| Available in play store | pending |
| Manual installation | done | can be installed by downloading
| Linking to server | done | By QR code or copying URL
| Independent use | done | User can install and adjust data collected themselves, view on server
| Study use | done | User can install and link to study, no changes allowed

| Sensor | status | notes |
|---|---|---|
| location geofencing | done | Can restrict location data to geographic circles or rectangles

