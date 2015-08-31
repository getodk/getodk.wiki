# Introduction

The ODK 2.0 tools share common libraries. This attempts to describe all the changes, by revision, across the various tools.

# Change Log

## rev 128 (May 2015)
Sync Alpha-2 ONLY
  * fix for incorrectly handling gzip data

## rev 127 (April 2015)
Sync Alpha-2 ONLY
  * corrections to conflict resolution activity "take server changes"

## rev 126 (February 2015)
Survey Beta-4

Tables Alpha-4

Sync Alpha-2

ApplicationDesigner Alpha-3

(AndroidCommon)
  * change to new sync protocol using hacked-down wink client
  * move ElementType and ElementDataType into REST API jar
  * add functionality to assist in mock unit testing (StaticStateManipulator)

(Survey)
  * misc. bug fixes.
  * updated javascript libraries
  * updates for rowpath

(Tables)
  * updated javascript libraries
  * use WebLogger instead of standard logger
  * updates for rowpath
  * add functionality to assist in mocked unit testing

(Sync)
  * requires ODK Aggregate 1.4.5
  * use wink client libraries
  * use rowpath for file attachments and optimize sync protocol.
  * optimize for efficient compressed protocol with NOT\_MODIFIED returns

(ApplicationDesigner / SurveyJS )
  * changes to support rowpath
  * writes definition.csv and properties.csv when formId equals tableId
  * eliminate need for Mac JS execution environment (use node instead)
  * updates to numerous demos
  * prototype SMS integration (needs APKs that are not yet public)

## rev 124 (October post release)

(AndroidCommon)
  * unified database layer

(Survey)
  * updated javascript libraries

(Tables)
  * unified database layer
  * remove many files (moved into androidCommon)

(Sync)
  * requires ODK Aggregate 1.4.4
  * only works when syncing to AppEngine (not local Tomcat server)
  * update sync protocol
  * move some database functionality into common database layer.

(ApplicationDesigner / SurveyJS )
  * fixes for incorrect SQL filter conditions
  * updates to agriculture demo form
  * misc. display bug fixes

## rev 122 (August 2014)
Survey Beta-3

Tables Alpha-3

Sync Alpha-1

ApplicationDesigner Alpha-2

(AndroidCommon)
  * add androidcommontest project (push directories down)
  * add sync AIDL (and wire it up)
  * support for 4.4.2 media provider changes
  * remove directory change watchers
  * remove Sherlock dependency
  * add About... menu (and licensing info display)

(Survey)
  * extract framework and assets files from embedded zip
  * use dbShim for all database interactions
  * legacy "form download" operates at the tableId level, not formId
  * change to publish to a tableId
  * change to support multiple revisions to the same instanceId when publishing to legacy pathway

(Tables)
  * add tablestest project (push directories down)
  * update 3rd party jar versions
  * restructure to isolate sync and database classes into their own package trees
  * remove SMS and Submit functionality
  * remove Java-layer graphing and calendering activites
  * revise CSV import to use standard one from ODK Aggregate REST api
  * extract framework and assets from embedded zip
  * numerous UI display changes
  * sync is now done by Sync APK

(Sync)
  * first release
  * requires ODK Aggregate 1.4.4

(ApplicationDesigner / SurveyJS )
  * add "Save to FileSystem" button in XLSXConverter
  * restore graph javascript (Tables)
  * fix various demo files
  * add color treatments to prompt types
  * add Ajax data queries
  * change to use database shim (dbShim) and eliminate W3Sql use in WebKit
  * zero-length strings are treated as nulls
  * adding ODK Scan demo files
  * adding Jane Goodall Institute Chimp-tracking "user-as-sensor" Tables app.

## rev 120 (March 2014)
Survey Beta-2

Tables Alpha-2

ApplicationDesigner Alpha-1

(AndroidCommon)
  * switch to use /sdcard/opendatakit
  * add local webserver (moving away from using a file content provider)
  * update sync protocol.

(Survey)
  * change to use local webserver (moving away from using a file content provider to vend WebKit content)
  * change to use survey.properties to store General and Admin settings

(Tables)
  * split conflict resolution activity into list- and row- levels
  * add edit/add via Collect/Survey to Control (from Tables) Javascript API
  * significant restructuring of data-model-related classes.

(ApplicationDesigner / SurveyJS )
  * rework to use grunt and node for ApplicationDesigner environment

## rev 116 (December 2013)
Survey Beta-1

  * initial release
  * new XLSX syntax
  * new device directory structure ( now under .../opendatakit/survey )
  * linked tables (subforms)
  * selects from linked tables, external csv files and web queries

### Usage

After downloading and installing, choose the 'down arrow' icon to access the Form Download screen. On that screen, select the following forms to download:
  * `Common Javascript Framework`
  * whatever other forms you want to try out

After downloading the forms, return to the form chooser screen by choosing the 'open folder' icon. On that screen, select the form to open.

The `Common Javascript Framework` form does not appear on this list because it is the underlying set of HTML, CSS and javascript libraries that process and render the form definitions. It appears as a form for downloading because it is separately upgradable from the Java code and because of the way the ODK Aggregate legacy integration works.

The application has been tested on Android 4.1 and higher devices. While it does work on 4.0 and earlier devices, not all features may function on those devices.  **_On the original 2.2.3 Droid, the first load of the form will leave you with a white screen_** while the system reads and interprets the javascript framework files. <font color='blue'><b>This can take minutes.</b></font>

## rev 105
  * fix bugs causing downloads of forms to fail.

## rev 103

  * you will need to delete the /odk/js directory and all forms.
  * this monitors and scans all folders under /odk for changes to the  /odk/xxx/forms and /odk/xxx/framework directories.  These are considered to be potential locations for ODK Survey apps.
  * ODK Survey can launch with different app names. These are directories under /odk/. Once named, and app cannot be renamed to a different app (data collection breaks).
  * database structures have changed.
  * various bug fixes, including back button retention on orientation changes.
  * forms on opendatakit-2 must be re-pulled (they have changed).

## rev 100

  * initial release.

### ODK Survey Basics

You **must** download forms from the ODK Aggregate server ( https://opendatakit-2.appspot.com ).

The `Default form` **_must always be present_** on the phone. If you delete it, no forms will render. The `Default form` contains the extensive set of Javascript for rendering the form screens.  This Javascript is based upon jQuery, jQueryMobile, Handlebars templates and Backbone.

The other downloaded forms include:
  * `Example Form` -- a form with many examples of data entry widgets
  * `Custom Appearance Form` -- a form demonstrating how the look and feel of the questionnaire can change by using custom CSS styles.
  * `Initial refrigerator information` -- together with `Refrigerator information update form`, this form demonstrates that ODK Survey can have two different form definitions that edit the same data values. This functionality is incompatible with the 1.x data pipeline, but these two forms show what will be possible with ODK Survey and the 2.0 data pipeline.
  * `Refrigerator information update form` -- see description for `Initial refrigerator information` above.

See [XLSConverter 2.0 documentation](XLSForm2Docs.md) for how to develop your own form definitions.

### Backward-compatible operations with ODK Aggregate

Once you have produced a form definition file (formDef.json) from the new XLSConverter 2.0 form definition, you can use the backward-compatibility function of ODK Survey to publish submissions into an existing ODK Aggregate 1.x server.

To do this,
  1. from a Windows PC...
  1. create a `forms` directory on your system and
  1. within this directory, create a sub-directory with a name like `example-media` where `example` would be a brief identifier for your form name. `example` should not contain any dashes (`-`). **The name of this sub-directory must end with `-media`**.
  1. within that sub-directory, place the `formDef.json` file produced by the XLSConverter 2.0 process.
  1. if you have any additional files, such as custom css files or images, etc., copy them into this directory.
  1. if you have any nested directories of images or css files, create a zip of each such directory, leave that in this sub-directory, and remove the nested directories.  For example, the `Default form` on the https://opendatakit-2.appspot.com site has many zip files holding the various Javascript libraries and resources it uses.  ODK Survey will in-place-unzip any `.zip` files after downloading them.
  1. Download (and save to a local file) http://collect2.opendatakit.googlecode.com/hg/form-files/convertToLegacy.hta This is a scripting app that will only run on Windows systems.
  1. Double-click the convertToLegacy.hta app to launch it.
  1. Paste the full directory path to the `forms` directory into the _Forms Directory:_ field and click _Generate_.
  1. The script will scan for sub-directories ending in `-media` and parse any `formDef.json` files contained within them, producing an ODK Aggregate 1.x-compatible XForms form definition file (.xml). These will be placed in the forms directory. So if you had `example-media`, an `example.xml` file would be generated in the forms directory.
  1. Now, run the ODK FormUploader 1.x tool [available here](https://opendatakit.org/downloads/download-info/odk-formuploader/) to upload the form definition files (and their `-media` folders) to your ODK Aggregate 1.x instance.
  1. You can now run ODK Survey, download these forms from ODK Aggregate 1.x and submit data into ODK Aggregate 1.x from ODK Survey.

<font color='blue'>NOTE: The converter script produces an XForms definition file (.xml) that is unusable by ODK Collect 1.x. It only contains enough information to support publishing of data into ODK Aggregate</font>

## rev 006 (December 2012)
Tables Alpha-1

  * initial release