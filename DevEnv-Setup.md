# For Implementers
## Installing the Emulator
_Note: The Android emulator is slow and buggy. If you can deploy on a real Android device, we highly recommend that approach._
  1. The emulator comes with the Android SDK. Follow the instructions at [downloading the SDK starter package](http://developer.android.com/sdk/installing.html#Installing). You do not have to install Eclipse or the ADT plugin at this stage.
  1. Install the version of Android SDK (2.3 up to 5.X) you'd like. Follow the instructions for [adding components](http://developer.android.com/sdk/adding-components.html). We recommend SDK Platform Android 4.4.4, Android SDK Tools, and Documentation for Android SDK. If you are using Windows, also get the USB Driver.
  1. Create an Android Virtual Device -- the configuration information for the emulator. Follow the instructions at [for creating an AVD](http://developer.android.com/guide/developing/eclipse-adt.html#AVD). We recommend Android 4.4.4 with a 512MiB SD card. Leave the other settings at defaults.
  1. Once you create your AVD, you can select and start it.
  1. Search the [software engineering support list](http://groups.google.com/group/opendatakit) for answers to your questions.

# For Developers

## Setup for Android
  1. [Install Eclipse, Android SDK, ADT Plugin](http://developer.android.com/sdk/index.html)
  1. [Install Hello World](http://developer.android.com/resources/tutorials/hello-world.html)
  1. [Read Git Tutorials](https://www.atlassian.com/git/tutorials/), [Install SourceTree](https://www.atlassian.com/software/sourcetree/overview)
  1. Search the [ODK software developer support list](http://groups.google.com/group/opendatakit-developers) for answers to your developer questions. For general usability questions about ODK search the [ODK community mailing list](http://groups.google.com/group/opendatakit). 

## Setup for AppEngine
  1. [Install Eclipse, Java SDK, Google Plugin](https://cloud.google.com/appengine/docs/java/tools/eclipse)
  1. [Work through the Tutorial](https://cloud.google.com/appengine/docs/java/gettingstarted/introduction)
  1. [Read Git Tutorials](https://www.atlassian.com/git/tutorials/), [Install SourceTree](https://www.atlassian.com/software/sourcetree/overview)
  1. Search the [ODK software developer support list](http://groups.google.com/group/opendatakit-developers) for answers to your developer questions. For general usability questions about ODK search the [ODK community mailing list](http://groups.google.com/group/opendatakit). 

## Setup for ODK 2.0 Tools
  1. Pull required projects from the remote repository into a single parent directory, containing a child directory for each project
  1. Ensure child folders containing each project are named the same as the GitHub repositories (e.g., "_projectname_") for each respective project
  1. Using SourceTree, update each project to the _development_ tip (rather than _master_ -- note that playservices has no development tip at this time)
  1. Import the entire directory into Eclipse using _Import Existing Project_
  