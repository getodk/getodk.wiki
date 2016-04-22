Welcome to the software developer wiki for opendatakit!

Our user documentation is [here](https://opendatakit.org/)

For setting up the development environment, see [here](https://github.com/opendatakit/opendatakit/wiki/DevEnv-Setup).

Tips for debugging are [here](https://github.com/opendatakit/opendatakit/wiki/DevEnv-Debugging-Tips).

Some ideas for 1.x and perhaps 2.0 contributions are [here](https://github.com/opendatakit/opendatakit/wiki/Project-Ideas). Notes on related projects in the UW-ICTD repository are [here](https://github.com/opendatakit/opendatakit/wiki/Project-Legacy-Notes). 

Two documents on the 1.x XForms specification are [here](https://github.com/opendatakit/opendatakit/wiki/XFormLogicExplained) and [here](https://github.com/opendatakit/opendatakit/wiki/XFormControlExtensionProposal). These are retained for historical purposes and give some insight into the development of the external group and field appearances.


# Google Code -to- GitHub Issue Number Correspondence

The issue# on GitHub is +1 from the issue number from GoogleCode. When issue #'s are given, if they refer to "(on Google Code)", then +1 to find them on GitHub.  This also applies to issue numbers in check-in comments prior to July 8, 2015.

# Core-Team-Supported Projects

## Released Projects

| Project Name | Details |
|--------------|---------|
| [Collect](https://github.com/opendatakit/collect) | Data collection tool (Android) |
| | [Release Notes](https://github.com/opendatakit/opendatakit/wiki/Collect-Release-Notes) |
| | [Troubleshooting](https://github.com/opendatakit/opendatakit/wiki/Collect-Troubleshooting) |
| | [Source Overview](https://github.com/opendatakit/opendatakit/wiki/Collect-Source-Code-Overview) |
| [google-play-services](https://github.com/opendatakit/google-play-services) | needed by Collect and the ODK 2.0 tools for  Google Maps support |
| [validate](https://github.com/opendatakit/validate) | validate form definitions and display errors |
| [briefcase](https://github.com/opendatakit/briefcase) | locally archive submissions and migrate across Aggregate servers |
| | [Release Notes](https://github.com/opendatakit/opendatakit/wiki/Briefcase-Release-Notes) |
| | [Briefcase-Aggregate APIs](https://github.com/opendatakit/opendatakit/wiki/Briefcase-Aggregate-API) |
| [formUploader](https://github.com/opendatakit/briefcase) | alternate entrypoint to briefcase to upload form definitions to Aggregate |
| | [Release Notes](https://github.com/opendatakit/opendatakit/wiki/FormUploader-Release-Notes) |
| [aggregate](https://github.com/opendatakit/aggregate) | webserver to host data-of-record from a data-collection effort |
| | [Release Notes](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Release-Notes) |
| | [AppEngine Troubleshooting](https://github.com/opendatakit/opendatakit/wiki/Aggregate-AppEngine-Troubleshooting) |
| | [Tomcat Troubleshooting](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Tomcat-Troubleshooting) |
| | [AWS Install](https://github.com/opendatakit/opendatakit/wiki/Aggregate-AWS-Install) |
| | [0.9.x -to- 1.x Migration](https://github.com/opendatakit/opendatakit/wiki/Aggregate-0.9.x-to-1.x-Migration) |
| | [Master-Slave Migration](https://github.com/opendatakit/opendatakit/wiki/Aggregate-AppEngine-Master-Slave-Migration) |
| | [Deployment Configuration](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Deployment-Configuration) |
| | [Database Structure](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Database-Structure) |
| | [Publisher Implementation Details](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Publishers-Implementation-Details) |
| | [Google Maps Engine Publisher Setup](https://github.com/opendatakit/opendatakit/wiki/Google-MapsEngine-Integration-Instructions) |
| | [Briefcase-Aggregate APIs](https://github.com/opendatakit/opendatakit/wiki/Briefcase-Aggregate-API) |
| | [ODK 2.0 Sync Protocol](https://github.com/opendatakit/opendatakit/wiki/ODK-2.0-Synchronization-API-%28RESTful%29) |
| | [Security Notes](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Security-Note) |
| | [Source Code Overview](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Source-Code-Overview) |
| | [Eclipse Setup](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Eclipse-Setup) |
| | [Uninstall Instructions](https://github.com/opendatakit/opendatakit/wiki/Aggregate-Uninstall-Instructions) |
| [aggregate-components](https://github.com/opendatakit/aggregate-components) | libraries used by Aggregate and test jigs |
| [sample-forms](https://github.com/opendatakit/sample-forms) | example forms |
| [breathcounter](https://github.com/opendatakit/breathcounter) | example app launched by Collect |
| [foneastra](https://github.com/opendatakit/foneastra) | standalone board for device control |
| | [Overview](https://github.com/opendatakit/opendatakit/wiki/FoneAstra) |
| [httpclientandroidlib](https://github.com/opendatakit/httpclientandroidlib) | script to repackage Apache Http jars |

## Unreleased Projects

NOTE: the Android projects below all generally depend upon the playservices project.

| Project Name | Details |
|--------------|---------|
| [Android Library](https://github.com/opendatakit/androidlibrary) | base library with AIDL defns |
| [Android Common](https://github.com/opendatakit/androidcommon) | common library for consumer wrappers |
| [Services](https://github.com/opendatakit/services) | webserver, database services and content providers |
| | [Combined Release Notes](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Release-Notes) |
| | [Technologies](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Technologies) |
| [Survey](https://github.com/opendatakit/survey) | survey app (akin to Collect) |
| | [Combined Release Notes](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Release-Notes) |
| | [Technologies](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Technologies) |
| [Tables](https://github.com/opendatakit/tables) | app-level navigation and table-level display graph and report | | [Combined Release Notes](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Release-Notes) |
| | [Technologies](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Technologies) |
| [Sync](https://github.com/opendatakit/sync) | synchronize data up to Aggregate |
| | [Combined Release Notes](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Release-Notes) |
| | [Technologies](https://github.com/opendatakit/opendatakit/wiki/Tools-Suite-Technologies) |
| | [ODK 2.0 Sync Protocol](https://github.com/opendatakit/opendatakit/wiki/ODK-2.0-Synchronization-API-%28RESTful%29) |
| [AppDesigner](https://github.com/opendatakit/app-designer) | design an ODK 2.0 app |
| | [Hosting on Static Webserver](https://github.com/opendatakit/opendatakit/wiki/Hosting-AppDesigner-On-Static-WebServer) |
| [Scan](https://github.com/opendatakit/scan) | scan a mark-sense form |
| | [Release Notes](https://github.com/opendatakit/opendatakit/wiki/Scan-Release-Notes) |
| | [Web App](https://github.com/opendatakit/opendatakit/wiki/Scan-Web-App-SetUp) |
| | [XLSX Scan form definition](https://github.com/opendatakit/opendatakit/wiki/Scan-XLSForm-Documentation) |
| [Sensors Framework](https://github.com/opendatakit/sensors) | framework for connecting sensors |
| | [Release Notes](https://github.com/opendatakit/opendatakit/wiki/Sensors-Framework-Release-Notes) |
| [Sensor Drivers](https://github.com/opendatakit/sensordrivers) | implementations for various sensors |
| | [Zebra Printer Driver Release Notes](https://github.com/opendatakit/opendatakit/wiki/Zebra-Printer-Driver-Release-Notes) |
| [Sync Client](https://github.com/opendatakit/sync-client) | standalone app to access Aggregate using ODK 2.0 RESTful API |
| [Suitcase](https://github.com/opendatakit/suitcase) | retrieve data in csv form from Aggregate


# Community-Supported Projects

| Project Name | Details |
|--------------|---------|
| [Build](https://github.com/opendatakit/build) | ODK Build graphical drag-and-drop form designer (see [README.md](https://github.com/opendatakit/build/blob/master/README.md)) |
| [Clinic](https://github.com/opendatakit/clinic) | Interfaces OpenMRS with ODK Collect |
| | [Overview](https://github.com/opendatakit/opendatakit/wiki/Clinic) |
| | [Clinic Patient Design](https://github.com/opendatakit/opendatakit/wiki/Clinic-Patient) |

# Unsupported Projects

If you want to become a maintainer for one of these projects, please contact us on the Google group for software engineering questions: [opendatakit-developers@](https://groups.google.com/forum/#!forum/opendatakit-developers)

| Project Name | Details |
|--------------|---------|
| [ActionBarSherlock](https://github.com/opendatakit/actionbarsherlock) | no longer used; required for early builds of ODK 2.0 tools when backward compatibility to Android 2.x devices was deemed important |
| [PlayLicensing](https://github.com/opendatakit/playlicensing) | no longer used; required for early builds of ODK Survey as we explored ways to distribute form definitions via the Google Play store |
| [Submit](https://github.com/opendatakit/submit) | background data submittal using the ODK 2.0 Synchronization protocol |
| [Dropbox](https://github.com/opendatakit/dropbox) | simple app that accepts and saves ODK Collect submissions to the file system |
| [Manage](https://github.com/opendatakit/manage) | control devices through push notifications |
| | [Overview](https://github.com/opendatakit/opendatakit/wiki/Manage) |
| | [ReadMe](https://github.com/opendatakit/opendatakit/wiki/Manage-ReadMe) |
| | [Design Document](https://github.com/opendatakit/opendatakit/wiki/Manage-Design-Document) |
| [RangeFinder](https://github.com/opendatakit/rangefinder) | APK for optically estimating range to objects |
| [Tasks](https://github.com/opendatakit/tasks) | ? |
| [Visualize](https://github.com/opendatakit/visualize) | ? |
| [Voice](https://github.com/opendatakit/voice) | IVR tree built upon Javarosa XForms |
| | [Overview](https://github.com/opendatakit/opendatakit/wiki/Voice) |
| [Listen](https://github.com/opendatakit/listen) | ? |