This page has a basic development guide.

koota-server is arranged as a Django project.
* kdata/ - The django app which currently contains all data
* koota_prj/ - This is the django "site" config.  It would not normally be included in an upstream project, but currently is because there is only one deployment.  Eventually this should be split into master and local settings.py.

# General data flows.
Storage pipeline:
* Data is sent via POST requests to /post/, which is `kdata/views.py:post`.
 * Other data sources can define other ingestion URLs.
 * These will save the data via the `kdata/views.py:save_data` function.
* Raw data is stored in the database.  Currently this is postgresql, but this is designed to be interchangable (and does not rely on relational semantics).
* Data is stored as (timestamp, device_id, remote_ip, data_length, data).

Extraction pipeline
* Data extraction request is made, from `kdata/views_data.py:device_data` or `kdata/group.py:group_data`.
* A database query is made that serves as an iterator over the data
  * `kdata/util.py:optimized_queryset_iterator` wraps this in order to balance caching with memory usage.
* The converter classes wrap this iterator
  * Raw mode: Converter.convert(queryset, time).  `time` is a function which converts a unixtime into a human-readable timestamp or leaves it as unixtime, depending on how the data is being used.
  * Error-handling mode: `x = Converter(queryset, time)`, `iterator = x.run()`.  This captures errors, saves some info, and then continues.  Error information is saved in `x.errors` and `x.errors_dict`.
* This converted iterator is passed to iterators that make CSV/JSON
* This is returned via StreamingHttpResponse.



# database vs Python classes
Devices and groups can have Python extension classes that define extra properties.  These are retrieved by the get_class method on the django instance, and returns a Python object (with self.dbrow being the Django model for the database row).  This is used to do advanced extension things which do not currently exist in the database.  For example, converters are defined on the device classes.

# Files

* kdata/
 * converter.py - converters.  A stand-alone file py2/3 compatible.  
 * devices.py - Currently defines all device-class Python codes, though future devices are being put into their own file.
 * group.py - Everything related to groups.  Adding, joining, etc.  Also has data download from groups.
 * funf_decrypt.py - From the upstream funf-scripts project.  Decrypts encrypted funf databases (modified to work as a module.
 * middleware.py - currently, just provides breadcrumbs.
 * models.py - django database models (for the ORM)
 * survey.py - All about surveys
 * tests.py - tests, but they are not very well done yet.
 * urls.py - All Koota URLs.
 * util.py - miscellaneous functions that are used in other modules.
 * views.py - General views.  Data POSTing, device lists, device config, 
 * views_admin.py - various administrtive views (so far: OTP and stats)
 * views_data.py - All about data downloading
 * views_funf.py - Everything about funf apps (views, converters, device class, etc)
 * templates/koota/ - All the HTML templates.  These define the web views
   * base.html - Base template that is inherited by all the others
 * management/commands - command line scripts runnable with `python manage.py $name`
* koota_prj/
 * settings.py: django settings.  Should be split so that it also imports local settings.
 * urls.py - General URLs.  Currently basic things like login, then includes kdata/urls.py at /.

