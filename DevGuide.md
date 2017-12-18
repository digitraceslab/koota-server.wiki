This page has a basic development and sysadmin/installation guide.  Note that as far as we know, there aren't any other installations, and installation is not very well documented.

koota-server is arranged as a Django project.
* kdata/ - The django app which currently contains all data
* koota_prj/ - This is the django "site" config.  It would not normally be included in an upstream project, but currently is because there is only one deployment.  If there is a `settings_local.py` file in this directory, this is imported into the project settings to provide local (non-git) settings.  `settings.py` is also the documentation/list of most of the settings needed to run Koota.

# General data flows.
Storage pipeline:
* Data is sent via POST requests to `/post/`, which is `kdata/views.py:post`.
 * Other data sources can define other ingestion URLs.  Several data sources have custom APIs which are implemented also.
 * These will save the data via the `kdata/views.py:save_data` function.
* Raw data is stored in the database.  Currently this is postgresql.  The raw data database is kept separate from the main database (containing user/device/groups etc), so that the data database can be managed separately, hosted separately, or even abstracted out.
  * There is basic support for an abstraction of data storage locations, but it's not highly developed yet.
  * In theory everything is designed so that data can be inserted as a write-only operation, but some devices make this difficult.
* Data is stored as (timestamp, device_id, remote_ip, data_length, data).
* In general, any type of storage backend can work (it's not required to be SQL) as long as you can search by (device_id, timestamp) which is a fairly flexible requirement.

Extraction pipeline
* Data extraction request is made, from `kdata/views_data.py:device_data` or `kdata/group.py:group_data`.
* A database query is made that serves as an iterator over the data
  * `kdata/util.py:optimized_queryset_iterator` wraps this in order to balance caching with memory usage.
* The converter classes wrap this iterator.  Most built-in ones can be seen in `kdata/converter.py`.
  * Raw mode: Converter.convert(queryset, time).  `time` is a function which converts a unixtime into a human-readable timestamp or leaves it as unixtime, depending on how the data is being used.
  * Error-handling mode: `x = Converter(queryset, time)`, `iterator = x.run()`.  This captures errors, saves some info, and then continues.  Error information is saved in `x.errors` and `x.errors_dict`.
* The converters apply any type of arbitrary transformation (as long as it operates row-by-row).
  * One row converted to zero, one, or more rows in output.
  * The basic use case is to convert raw data into usable data
  * More advanced use is preserving privacy: hashing, aggregating timestamps, and so on.
  * Converters can always save history in order to do more clever things (e.g. some converters save history until the next day comes, then perform day aggregation operations). 
* This converted iterator is passed to iterators that make CSV/JSON.
* This is returned via a StreamingHttpResponse.
* Too large of data extraction will surely eventually fail, and in that case paging will need to be added.  However, this is only by timeouts, everything is implemented is streams so memory usage will not grow as more data is extracted.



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

# Installation and management.
* This is a Django webapp.  It is usually kept up to date with the latest Django.
* Installation is nothing fancy, follow the normal Django procedures.  We run under uwsgi, but nothing should depend on that.  `koota_prj` has the sample django "site" configuration, including the `settings.py` and `urls.py` templates which you should basically directly use, modifying as needed.  This includes all the necessary API URLs.
* We use postgres as a database, but there should not be tight binding to this.  Still, postgres has support for big fields, and there may be some unexpected dependencies on postgres.  postgres is safest to use.
* When we run it, we have tended to use different URLs for the user interface, stable data server, and self-signed certificate server (and optionally dev server and nossl server if you really need it).  In settings, you can turn on and off different components for each instance.

