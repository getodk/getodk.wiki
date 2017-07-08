# Javascript Structure

This document is accurate as of rev 210, July 6, 2017.

## Injected Interfaces

The Java framework on the Android device injects two Java interfaces (`odkCommonIf` and `odkDataIf`) into both *ODK Tables* and *ODK Survey* WebKits. Additionally, it injects one additional Java interface into each: `odkTablesIf` into *ODK Tables* WebKits and `odkSurveyStateManagement` into *ODK Survey* WebKits.

Within the Javascript, it is expected that all interactions with these interfaces will be done through wrapper objects. Specifically, for *odkCommonIf* and *odkDataIf*, Javascript programmers would invoke methods on the `odkCommon` and `odkData` objects defined in

    system/js/odkCommon.js
    system/js/odkData.js

The *ODK Tables*-specific interface is interacted with via the `odkTables` object defined in:

    system/tables/js/odkTables.js

This wrapper object mostly invokes `odkCommon` to perform its actions, but does call the `odkTablesIf` injected interface's one method to load the list view portion of the split-screen detail-with-list-view layout.

The *ODK Survey* interface is invoked within the Javascript that implements the survey presentation and navigation logic and should not be directly called by form designers.


### odkCommon.js

This creates a `window.odkCommon` object that wraps calls to the injected `odkCommonIf` Java interface. When loaded inside the App Designer, it also creates a mock implementation of the injected interface.

This [class](https://github.com/opendatakit/app-designer/blob/development/app/system/js/odkCommon.js) provides support for:

 1. obtaining information about the runtime environment (e.g., Android OS version, etc.)
 1. obtaining information about the currently-selected locale.
 1. obtain the active user.
 1. obtain system properties (e.g., deviceId).
 1. emitting log messages to an application log.
 1. translations of text, media files and urls.
 1. conversion functions for retrieving and storing timestamps and intervals.
 1. storing and retrieving session variables (transient values that persist for the lifetime of this WebKit).
 1. converting relative paths of configuration files and of row-level attachments into URLs suitable for use in HTML documents (e.g., image src attributes).
 1. constructing form references used to launch ODK Survey.
 1. invoking arbitrary intents (external programs) on Android devices.
 1. obtaining the results from an intent that was previously invoked.
 1. exiting the current WebKit and specifying a return intent status value and extras bundle.

The explicit session variable interfaces (`odkCommon.getSessionVariable(elementPath)` and `odkCommon.setSessionVariable(elementPath, value)`) provide a mechanism to preserve the state of a webpage within the Java Activity stack so that no matter how nested the call stack to external applications becomes, it can be unwound and the state of the webpage recovered. Similarly, the invoking of arbitrary intents and the retrieving of their result intent status and extras bundle (excluding byte arrays) provides direct access to Android's native application inter-operation capabilities from within the WebKit.  This interface is used within *ODK Survey* for media captures; the internal methods that accomplish this are in `system/survey/js/odkSurvey.js`. Within *ODK Tables*, this capability is used to navigate between HTML pages for general content, list views, and detail views (largely via the higher-level methods of the `odkTables` wrapper object). As a webpage designer, there is nothing preventing you from performing media captures from *ODK Tables* web pages, or from defining custom prompts within *ODK Survey* that launch into *ODK Tables* list views, etc. by leveraging one or the other of the `odkSurvey` or `odkTables` objects.

### odkData.js

This creates a `window.odkData` object that wraps calls to the injected `odkDataIf` Java interface. When loaded inside the App Designer, a mock implementation of the injected interface is loaded that uses W3C SQL to emulate the injected interface's capabilities.

This class provides support for asynchronous interactions with a SQL database (internally, this is implemented via a SQLite database).

The interaction to get the active user's roles would be:

    // declare a success function
    var successFn = function( resultObj ) {
      // do success handling
      var roles = resultObj.getRoles();
      // this will be a list of the roles and groups the user
      // belongs to.
    };
    // declare the failure function
    var failureFn = function( errorMsg) {
      // errorMsg is a text string. Typically the getMessage()
      // of the Java Exception that occurred during processing. 
      // do failure handling
    };
    //
    // make the asynchronous request
    odkData.getRoles(successFn, failureFn);

If the request failed, the `errorMsg` is the message returned from within the Java layer. As noted, this is typically the `getMessage()` of an exception. 

Otherwise, the `resultObj` returned contains information about the outcome. This object is a wrapper object with accessor methods defined [here](https://github.com/opendatakit/app-designer/blob/development/app/system/js/odkData.js#L349) 

NOTE: 
 1. the color information is only present within *ODK Tables*. It is not computed and returned within *ODK Survey*.
 1. the display names will need to be localized before use. See the APIs provided by `odkCommon`.

### odkTables.js

As noted, this is here:

    system/tables/js/odkTables.js

It provides methods to open *ODK Tables* generic web pages and list and detail views. These are generally just wrappers for calls to `odkCommon` to invoke the intents for those views.

### odkSurvey.js

As noted, this is here:

    system/survey/js/odkSurvey.js

It provides methods to capture media files and. like `odkTables` these are generally just wrappers for calls to `odkCommon` to invoke the intents for those actions.

### other system/survey/js files

These files are generally not used by web page developers. They implement the survey form execution logic and their functions will be broadly covered later in this document.

## Configuration File Structure

A complimentary description is provided in the user-level documentation. The tool suite stores its configuration and data files on the SDCard in a directory structure rooted at `opendatakit`. The directories underneath this are *application names* and provide isolation of data and configuration from one user-defined application to the next. By default, if not specified, the *application name* is assumed to be `default`. Underneath this are 4 top-level directories:

    /opendatakit/{appName}
        /config
            /assets -- common shared configuration
                app.properties -- application properties
                index.html -- HTML home page for *ODK Tables* (if configured)
                /css -- common css files
                /fonts -- common font files
                /img -- common image files
                /js -- common javascript files written by you
                /libs -- common 3rd party javascript libraries
                ... additional directories and files
                ... 
                tables.init -- identifies what to process during initialization
                /csv/{tableId}[.{qualifier}].csv
                /csv/{tableId}/instances/{cleanrowId}/{row-level-attachment-files}
                ...
                /framework/frameworkDefinitions.js -- shared translations 
                /framework/forms/framework/framework.xlsx -- XLSX framework form
                /framework/forms/framework/formDef.json   -- created from XLSX

            /tables
                /{tableId}/definition.csv  -- defines the data model of the table
                /{tableId}/properties.csv  -- properties of the tableId
                /{tableId}/forms/{formId}/{formId}.xlsx   -- XLSX form
                /{tableId}/forms/{formId}/formDef.json    -- created from XLSX
                ... optional additional form definition files
                /{tableId}/forms/{formId}/customTheme.css
                /{tableId}/forms/{formId}/customStyles.css
                /{tableId}/forms/{formId}/customPromptTypes.js
                /{tableId}/forms/{formId}/customScreeenTypes.js
                /{tableId}/forms/{formId}/{other-files}
                ... end optional additional form definition files
                /{tableId}/html/{optional-html-files}.html
                /{tableId}/js/{optional-js-files}.js
                ... any other directories and files you might want
                ... 
        /data       - database and file attachments for this application
        /system     - internally managed javascript files and configuration
            /js/odkData.js
            /js/odkCommon.js
            /tables/js/odkTables.js -- wrapper for odkTables functionality
            /survey/js/odkSurvey.js -- wrapper for odkSurvey functionality
            ... the remaining files are not directly accessed
            /lib/...  -- 3rd party libraries used by *ODK Survey*
            index.html -- *ODK Survey* top-level HTML
            /js/mock/... -- mock interfaces used in App Designer
            /survey/js/... -- *ODK Survey* javascript
            /survey/templates/... -- *ODK Survey* handlebars templates
        /output     - holds logging files, exported data
        /permanent  - available for device-only content (e.g., map tiles)

## Internationalization

Internationalization of web page content is achieved through the API exposed in the `odkCommon` object and the configuration contained in the XLSX files for the framework form and for the forms with formIds that match their tableIds. I.e., 

    /opendatakit/{appName}/config
       /assets/framework/forms/framework/framework.xlsx
       /tables/{tableId}/forms/{tableId}/{tableId}.xlsx

Within the framework XLSX file, the `framework_translations` sheet defines the translations for all of the *ODK Survey* form labels and prompts. On this page, the `string_token` column contains the identifier for a particular label or prompt translation. The `text.default` column provides the default translation for that label or prompt, and all subsequent `text.{langCode}` columns provide translations for each of those specific language codes (e.g., {langCode} might be `es` for Spanish). If the label or prompt supports image or media enhancements, there will also be `image.default` and `image.{langCode}` or `audio...` or `video...` columns providing differing content for those.

Also within the framework XLSX file, there can be an optional `common_translations` sheet following the same format as the `framework_translations` sheet. This can be used to provide an application-wide set of translations.

Similarly, within the `{tableId}.xlsx` file, there can be an optional `table_specific_translations` sheet that also follows the same format as the `framework_translations` sheet. This is used to provide a table-specific set of translations.

### Defining the available locales

The list of `{appName}`-wide locales and the default locale are specified on the framework form's `settings` sheet. Individual *ODK Survey* forms may define additional translations, but those will be form-specific and are not available to *ODK Tables* web pages.

Locales are defined in two steps. 

First, the `survey` row under the `setting_name` column on the `settings` sheet should have an explicit translation for each locale. Do this by creating columns labeled `display.title.text.{langCode}` for each locale `{langCode}`. It is recommended that you use the Android 2-letter language codes. These are the  2-letter ISO 639-1 language codes, with the exception that `iw` is used for Hebrew, `ji` is used for Yiddish, and `in` is used for Indonesian. Using these 2-letter codes will enable use of the Android system locale for selection of the display language if the `{apppName}` is so configured.

Second, for each of these `{langCode}` values, create a row on the `settings` sheet with that `{langCode}` value under the `setting_name` column. Then create columns labeled `display.locale.text.{langCode}` across the top of the `settings` sheet. Provide translations for this language choice or, alternatively, define those translations on the `common_translations` sheet and reference the corresponding `string_token` under a single `display.locale` column.

The default locale will be the top-most `{langCode}` locale that you specify on the `settings` sheet. 

### Referencing translations in *ODK Survey* XLSX files

To reference these translations within a question prompt in a survey, instead of specifying a value under a `display.prompt.text` column, you would create a `display.prompt` column and place the `string_token` from the translations sheet into that column, leaving any `display.prompt....` columns empty.  The same applies for hint and title text.

And, finally, in all surveys, you can always provide on-the-spot translations for a prompt label by creating another column `display.prompt.text.{langCode}` and specifying the translation for that language code directly on the survey sheet.

### Referencing translations in *ODK Tables* web pages

In order to access translations, your web page must load the `commonDefinitions.js` file and the `tableSpecificDefinitions.js` files. Within *ODK Tables* web pages, you can then obtain the appropriate translation via:

    var locale = odkCommon.getPreferredLocale();
    // obtain the text translation for the 'my_string_token' token.
    var translatedString = odkCommon.localizeText(locale, 'my_string_token');

Additional methods are available within `odkCommon` to test whether a translation exists, and to obtain a localized image, audio or video URL.  Refer to that file for the available methods.

### Accessing the list of locales and default locale

And finally, to access the list of locales, you can directly access that via:

    window.odkCommonDefinitions._locales.value

This is an array of objects (no particular order). Each object has a `display.locale` entry that can be translated to the current display language, and a `name` which is the `{langCode}` for that locale.

And the default locale is available at:

    window.odkCommonDefinitions._default_locale.value


### XLSXConverter Production of Translations

After defining your translations on the framework and tableId XLSX files, the XLSXConverter must be run on these files to generate the translation files.

When the XLSXConverter processes the `framework.xlsx` file and emits two files (in addition to the `formDef.json`):


    /opendatakit/{appName}/config
       /assets/commonDefinitions.js
       /assets/framework/frameworkDefinitions.js

Of these, the `frameworkDefinitions.js` just contains a representation for the content of the `framework_translations` sheet.

The `commonDefinitions.js` contains the content of the `common_translations` sheet and the list of locales and the default locale from the `settings` sheet (as described in the previous section)

When the XLSXConverter processes the `{tableId}.xlsx` file, it emits three files (in addition to the `formDef.json`):


    /opendatakit/{appName}/config
       /tables/{tableId}/definition.csv -- data definition
       /tables/{tableId}/properties.csv -- table properties
       /tables/{tableId}/tableSpecificDefinitions.js 

The last of these, `tableSpecificDefinitions.js`, holds a representation for the content of the `table_specific_translations` sheet.

## *ODK Tables* web pages

*ODK Tables* does not impose any structure to the HTML files a user may write. While the `odkDataIf` and `odkCommonIf` interfaces will always be injected into the WebKit, it is up to the user whether or not they make use of them (which generally means loading the `odkData` and `odkCommon` wrapper objects). A typical HTML file might be as follows:

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
    <html>
        <head>
            <meta name="viewport" content="width=device-width, initial-scale=1.0" />
            <link href="../../../assets/css/your.css" type="text/css" rel="stylesheet" />
            <script type="text/javascript" src="../../../assets/commonDefinitions.js"></script>
            <script type="text/javascript" src="../tableSpecificDefinitions.js"></script>
            <script type="text/javascript" src="../../../../system/js/odkCommon.js"></script>
            <script type="text/javascript" src="../../../../system/js/odkData.js"></script>
            <script type="text/javascript" src="../../../../system/tables/js/odkTables.js"></script>
            <script type="text/javascript" src="../../../assets/libs/jquery-3.2.1.js"></script>
            <script type="text/javascript" src="../js/example.js"></script>
        </head>
        <body>
            <br>
            <a href="#" onclick="odkTables.openTableToListView(null,
              'visit',
              'plot_id = ?',
              [exampleResultSet.getRowId(0)],
              'config/tables/example/html/example_list.html');">Examples</a>
            <script>
                $(display);  // calls the display() function in example.js when document ready
            </script>
        </body>
    </html>

The `DOCTYPE` header defines the file compliance level (in this case, HTML 4.01 Transitional).

The `<head>` section sets the viewport and loads your css file. It will then typically load the 5 standard javascript files needed to support translations and the injected interfaces (`commonDefinitions.js`, `tableSpecificDefinitions.js`, `odkCommon.js`, `odkData.js`, and `odkTables.js`). This example then loads the 3rd-party javascript libraries that the user needs and which the user has provided in the `/config/assets/libs` directory and, finally, loads the javascript file they crafted that is specific to this web page (`example.js`).

Once all the scripts and resources on the page have loaded, the script tag at the bottom of the `<body>` section will invoke the display() function which was presumably specified in the user's `example.js` file.

If the web page can launch other web pages or external applications, and if it cares about the status of those requests or needs to process the extras in the result intents returned from those requests (e.g., to interpret a barcode), then the user's `display()` function, after it has initialized the page, should register a listener for action outcomes and call that listener once, directly, to process any outcome received prior to that registration (it will commonly be the case that these will have been received prior to the registration of this listener). 

See the comments at the top of the `odkCommon.js` file for details.

# *ODK Survey* form processing

The XLSXConverter converts the XLSX file defining an *ODK Survey* form into a JSON representation of that form. This representation is then layered on top of the generic *ODK Survey* javascript framework to produce the javascript code that is executed when filling out the form.

The primary building blocks of this generic *ODK Survey* javascript framework are:

  * bootstrap  - for prompt UI and behavior
  * Handlebars - for HTML content rendering
  * Backbone   - for event handling within prompts
  * requirejs  - for module dependencies and loading
  * jquery     - generic utility functions
  * underscore - generic utility functions
  * moment     - date and time handling support

Some additional libraries are use for specific widgets and capabilities (e.g., d3 for graphing, combodate for calendar widgets).

The *ODK Survey* javascript framework then adds form navigation, data validation, data storage and data retrieval functions. Central to this framework is the **calling context** which provides a continuation abstraction for chaining and resuming processing during asynchronous interactions.

The following sections will outline:
  * *ODK Survey* Calling Contexts (ctxt)
  * *ODK Survey* javascript modules
  * *ODK Survey* control flow overview
  * *ODK Survey* primitive controller actions
  * *ODK Survey* formDef.json structure

## *ODK Survey* Calling Contexts (ctxt)

The success and failure callbacks used within the `odkData` API are also used throughout the *ODK Survey* javascript. These are so common, that they are passed into functions as a single "calling context" argument, generally named `ctxt`. Whereas many libraries have success and failure callbacks:

    obj.action(successCallbackFn, failureCallbackFn);

the *ODK Survey* javascript would just pass in the ctxt object:

    obj.action(ctxt);

This `ctxt` object consists, at a minimum, of a `success` function and a `failure` function. The `failure` function generally takes one argument which is an object containing a `message` field that holds an error message. The `success` function may pass in an argument or not. 

These calling contexts are created, tracked and managed by the `controller` class via:

    window.controller.newContext( event )  -- when needed during event processing
    window.controller.newCallbackContext() -- on callbacks from Java shim
    window.controller.newStartContext() -- special case
    window.controller.newFatalContext() -- special case

The ctxt object extends the baseContext defined within controller, which has:

    {
    	contextChain: [],
    	append: function( method, detail ) {...},
    	success: function() {...},
    	failure: function(msg) {...},
    }

A well-written `success()` or `failure(msg)` function will perform its actions then call the success or failure function of the parent instance from which it is extended.  So you will often see code like this in *ODK Survey* javascript:

    var that = this;
    this.render($.extend({}, ctxt, { success: function() {
            that.postRender(ctxt);
        }, failure: function(msg) {
            ctxt.append(“mymethod”, “unable to render”);
            ctxt.failure(msg);
        } });

Where `postRender(ctxt)` will be responsible for calling the success or failure methods of the ctxt object that was extended and passed into the render() method.  The failure(msg) code, in contrast, just logs a message to the context log (via append(), discussed below), and calls the parent instance’s failure function.

By always calling the parent instance’s success or failure function, you can do interesting things, like implement mutexes -- because you are always assured that if you extend a ctxt, that one of your failure(msg) and success() functions will always be called.

The failure(msg) function takes an argument, which is an object that may contain an optional 
‘message’ parameter, which could be a description of what the failure was. This is used during validation.

The use of the ctxt object enables you to store values within the ctxt, and ensure that these are available later in your code, or, via extending it, to change the success function so that it takes an argument, etc., as needed by your code (the database layer quite frequently needs to pass values into the ctxt success method).

The append() function on the context enables you to append a log record to the context. The baseContext’s success() and failure(msg) methods both cause the accumulated log messages to be written via the odkCommon.log(). On Chrome, the log message is suppressed. On Android, it is written to the `/opendatakit/{appName}/output/logging` directory and emitted in the system log if an error or warning.

The ‘seq:’ and ‘seqAtEnd:’ values emitted in these logs are useful for understanding what events are processed concurrently within the javascript. ‘seq’ is the sequence number of this context, and ‘seqAtEnd’ is the sequence number of the newest context in-process at the time this context completes.

Note that when interacting with other asynchronous frameworks, it is easy to convert from ctxt-based style to the success/failure function style:

    fwk.action( function() { ctxt.success(); }, function() { ctxt.failure(); } );

Finally, these calling contexts are very similar to javascript promises. However, within the *ODK Survey* javascript, the typical construction is to insert processing steps before taking the success or failure action of the incoming calling context. In contrast, with promises, the typical construction is to append processing steps upon completion of the promise. 

In the rare cases when it is necessary to append actions after a calling context chain completes (like the Promise model), two APIs are provided:

    ctxt.setChainedContext(aCtxt);
    ctxt.setTerminalContext(aCtxt);

Chained contexts are executed in-order, depth-first, from first registered to last registered, after which all terminal contexts are executed in the order in which they were collected from within all of the executed chained contexts. In practice, the *ODK Survey* javascript framework only makes use of terminal contexts, and those usages only register a single terminal context.

## *ODK Survey* javascript modules

All user forms processed within *ODK Survey* load the same HTML file. Form-specific content and behaviors are specified via the `window.location.hash` portion of the URL. The common HTML file is here:

    /opendatakit/{appName}/system/index.html

and its contents (as of July 2017) are:

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
    <html>
    <head>
        <meta http-equiv="content-type" content="text/html; charset=UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>OpenDataKit Common Javascript Framework</title>
        <link rel="stylesheet" type="text/css" id="custom-styles" />
        <link rel="stylesheet" type="text/css" id="theme" href="libs/bootstrap-3.3.7-    dist/css/bootstrap.min.css" />
        <link rel="stylesheet" type="text/css" href="../config/assets/css/odk-survey.css" />
        <link rel="stylesheet" type="text/css" id="theme" href="libs/spinner/waitMe.css" />
    	<script type="text/javascript" src="../config/assets/framework/frameworkDefinitions.js"></script>
    	<script type="text/javascript" src="../config/assets/commonDefinitions.js"></script>
        <script type="text/javascript" src="js/odkCommon.js"></script>
        <script type="text/javascript" src="js/odkData.js"></script>
        <script type="text/javascript" src="tables/js/odkTables.js"></script>
        <script type="text/javascript" src="survey/js/odkSurvey.js"></script>
        <script type="text/javascript" src="survey/js/odkSurveyStateManagement.js"></script>
        <noscript>This page requires javascript and a Chrome or WebKit browser</noscript>
    </head>
    <body>
        <div id="block-ui"></div>
        <div class="odk-page">
            <div class="odk-screen">
                <div class="odk-toolbar"></div>
                <div class="odk-scroll">
                    <div class="odk-container">Please wait...</div>
                </div>
                <div class="odk-footer"></div>
            </div>
        </div>
        <script type="text/javascript" data-main="survey/js/main" src="libs/require.2.3.3.js"></script>
    </body>
    </html>

This loads a `/config/assets/css/odk-survey.css` file that users can customize, loads the common javascript wrapper objects and translation files, and finally triggers `requirejs` to load the framework and (eventually) process the `window.location.hash` to load and interpret the form definition.

The `requirejs` module management framework, under the direction of the `/system/survey/js/main.js` configuration and initialization file, loads the javascript files used by the *ODK Survey* form framework.

Listed alphabetically, these are:

  * builder - responsible for reading the formDef.json and initializing the controller with the list of prompts in the survey. 
  * controller - handles the logic for moving from one prompt to the next; this includes pre- and post- actions and performing the validation logic.
  * database - Handles the interactions with the `odkData` interface to the database. This also constructs and maintains the in-memory model description holding the form definition and the instance’s data and of the structure of the table in which it is stored.
  * databaseUtils - contains utility functions for transforming between the database storage strings and the javascript reconstructions in the model.
  * formulaFunctions - common functions accessible from the user's Javascript eval environment (for use within their formulas).
  * handlebarsHelpers - Handlebars helper functions for use within handlebars templates. These are invoked via `{{helperFunction arg1}}` or `{{helperFunction arg1 arg2}}` within the handlebars templates.
  * main - the `requirejs` configuration and initialization file loaded via `index.html` that guides the javascript loading process. It waits for various components to load, cleans up the WebKit URL, and invokes `parsequery.changeUrlHash(ctxt)`.
  * odkSurvey - simple wrapper for invoking the various media capture actions exposed by *ODK Survey*
  * odkSurveyStateManagement - this is used only within App Designer to simulate the injected Java interface of the same name.
  * opendatakit - a random collection of methods that don't quite belong anywhere. Some of these cache and wrap requests to the `odkCommon` layer.
  * parsequery - responsible for parsing the hash fragment and triggering the building of the form, the triggering the initialization of the data table, changing of the viewed page, etc.
  * prompts - the core set of prompts defined by the *ODK Survey* javascript framework.  The first of these, `base`, defines the basic operation of a prompt.
  * promptTypes - due to the way `requirejs` works, this defines an empty object into which the prompts (above) are inserted. 
  * screenManager - handles the rendering of a screen, including any please-wait or other in-progress notifications, and the events that initiate actions on that screen (e.g., change language, swipe left/right, back/forward button clicks).  Many of those actions invoke methods on the `controller` to complete.  Note that rendering of the prompts within a screen (equivalent to an ODK Collect field-list) are handled within the definition of the screen.
  * screens - the core set of screen renderers defined by the *ODK Survey* javascript framework. This includes the templating screen for customized layouts and the standard screen renderer.
  * screenTypes - due to the way `requirejs` works, this defines an empty object into which the screens (above) are inserted.

## *ODK Survey* control flow overview

### `index.html` Initialization Sequence

The `index.html` file explicitly loads these script files:
  * frameworkDefinitions.js - translations for standard *ODK Survey* buttons and prompts
  * commonDefinitions.js - application-wide translations defined by the user
  * odkCommon.js - wrapper object for `odkCommonIf` injected Java interface
  * odkData.js - wrapper object for `odkDataIf` injected Java interface
  * odkTables.js - wrapper object for `odkTablesIf` injected Java interface and convenience methods for *ODK Tables* navigation actions.
  * odkSurvey.js - wrapper object providing convenience methods for media capture interactions.
  * odkSurveyStateManagement.js - mock object used only within App Designer to provide functionality equivalent to the injected Java interface by the same name.
  * require.js - the requirejs module management library
  * main.js - loaded indirectly by requirejs to begin the module-load process
 
The relatively rapid loading of `index.html` very quickly presents ‘Please wait...’ to the user. This is not internationalized. Once the *ODK Survey* framework is initialized, this will change to an internationalized prompt (using the `waiting_text` translations), and then be replaced by the requested screen in the form (or first screen of the form) when the form definition is fully processed.

### Main

The `main.js` file declares the interdependencies among the various javascript frameworks. It relies on `requirejs` for package dependency management and loading. The code first loads jquery and an extended regEx library (for Unicode strings). Once those are loaded, it then loads additional 3rd party libraries and the main *ODK Survey* javascript framework files via:

    require([ 'spinner', 'databaseUtils', 'opendatakit', 'database', 'parsequery',
                            'builder', 'controller', 'd3', 'jqueryCsv', 'combodate'],
      function(...) {...})

Once the ODK frameworks has loaded, the body of the function is executed. The body then initializes the parsequery object (needed to avoid circular references):

    parsequery.initialize(controller,builder);

And then either triggers a reload to clean up the `window.location` value or initiates the parsing of the formDef.json specified in the URL location.hash via:

    parsequery.changeUrlHash(ctxt);

### Parsequery

`parsequery` has two main entry points. The first:

    parsequery.changeUrlHash(ctxt) {
        parsequery._parseParameters(wrappedCtxt);
        // when complete:
        that.controller.registerQueuedActionAvailableListener(ctxt, opendatakit.getRefId());

parses the formDef and calls the controller to initiate the processing of data callbacks from the Java layer. 

The second entry point is `_prepAndSwitchUI`, which is called deep within the processing performed inside `changeUrlHash(ctxt)` and also by the `controller` when opening a specific `instanceId` within a form. That entry point assumes that the tableId and formId have not changed from what they currently are.

`parsequery._parseParameters(ctxt)` has the following flow (accomplished with many asynchronous processing steps -- arguments are omitted):

    parsequery._parseParameters() {
        if ( !sameForm ) {
            controller.reset( function() {
                // webpage now displays ‘Please wait...’ with translations
                parseQuery._parseFormDefFile();
            });
        } else {
            parseQuery._parseQueryParameterContinuation();
        }
    }

    // called to load the (new) formDef.json
    parseQuery._parseFormDefFile() {
        requirejs( ‘formDef.json’, function() {
            parseQuery._parseQueryParameterContinuation();
        })
    }

    // called to interpret hash parameters after formDef.json loaded
    // If the tableId is changed, load information about the tableId
    // from the database layer so we know what fields are in it.
    // Otherwise, interpret the formDef.json and construct the 
    // javascript objects that are used to render that form.
    // And, once the object tree is initialized, call
    // _prepAndSwitchUI() to render the specified screen in that form.
    parseQuery._parseQueryParameterContinuation() {
        if ( !sameTable ) {
            controller.reset( function() {
                // webpage now displays ‘Please wait...’ with translations
                // Load information about the tableId from the database
                // layer so we know what fields are in it.
                database.initializeTables(function() {
                    // parse and construct form objects
                    builder.buildSurvey( function() {
                        // render the specified screen in this form
                        parseQuery._prepAndSwitchUI();
                    });
                });
            });
        } else if ( !sameForm ) {
            controller.reset( function() {
                // webpage now displays ‘Please wait...’ with translations
                // parse and construct form objects
                builder.buildSurvey( function() {
                    // render the specified screen in this form
                    parseQuery._prepAndSwitchUI();
                });
            });
        } else if ( !sameInstance ) {
            controller.reset( function() {
                // webpage now displays ‘Please wait...’ with translations
                // render the specified screen in this form
                parseQuery._prepAndSwitchUI();
            });
        } else {
            // render the specified screen in this form
            parseQuery._prepAndSwitchUI();
        }
    }

    // retrieve and cache information for the instanceId (row) 
    // being manipulated (if any) and render the specified screen
    // in the current form
    parseQuery._prepAndSwitchUI() {
        database.initializeInstance( function() {
            controller.startAtScreenPath(ctxt, screenPath);
        });
    }

From this flow, you can see that the rough sequence of flow is:

  1. controller.reset() is called to display ‘Please wait...’
  1. database.initializeTables() to retrieve metadata about the tableId. 
  1. builder.buildSurvey() to process the raw formDef.json file.
  1. database.initializeInstance() creates the initial (largely empty) row of an instanceId (if it is new) and reads the data for the instanceId from the database (if it is pre-existing), sets the current instance id and populates the mdl with the values for that instance id.
  1. controller.startAtScreenPath() is called to direct the*ODK Survey* javascript framework to display the requested screen.
  1. controller.registerQueuedActionAvailableListener() is called to initiate the processing of any Java data callbacks (e.g., responses from intents).

### Builder

Builder's only entry point is `buildSurvey`. This attempts to load several well-known files and then processes the `formDef.json`.

It begins by attempting to load (in order):

    /opendatakit/{appName}
         /config/tables/{tableId}/tableSpecificDefinitions.js
         /config/tables/{tableId}/forms/{formId}/customScreenTypes.js
         /config/tables/{tableId}/forms/{formId}/customPromptTypes.js

The file `tableSpecificDefinitions.js` contains the translations described earlier.

The `customScreenTypes.js` file contains user-defined screen types. These should follow the constructions of the basic screens defined in `/system/survey/js/screens.js` and should be stored as property fields inside the `screenTypes` object.

The `customPromptTypes.js` file contains user-defined prompt types. These should follow the constructions of the basic prompts defined in `/system/survey/js/prompts .js` and should be stored as property fields inside the `promptTypes` object.

The `column_types` field in the `specification` object within the `formDef.json` is a map consisting of column names and their expected column types. This is used to convert ordinary text describing a calculation into javascript functions that perform the calculation (via `eval`). For simplicity, these column names are interpreted independent of the sheet within the XLSX file from which the `formDef.json` is constructed. The allowed values for column types is only partially extensible as it must be interpreted and processed within the builder. The valid column types are:

  * function
  * formula
  * formula(arg1[, arg2[,...]])
  * requirejs_path

Columns with the `function` type are expected to contain column values ({columnValue}) that are a text string that can be evaluated as a function definition -- e.g., {columnValue} would be something like: `function() { return 3; }`.

The `formula` type and the `formula(...)` type are expected to have {columnValue} be an expression that is the return value of a function. These are wrapped by the builder to construct either 

    function() { return ({columnValue}); }

or

    function(arg1[, arg2[,...]) { return ({columnValue}); }

Function and formula column types have their content evaluated in the context of the methods exposed by `formulaFunctions` to produce javascript functions. Because they are evaluated within the `formulaFunctions` context, they only have limited access to the internals of the *ODK Survey* framework. This intentionally limits their power and the potential for damage that they might otherwise wreak.

The `requirejs_path` type causes builder to prefix the path to the form's directory. This supports referencing custom prompt templates and, potentially, images and other media, that are stored in the form directory.

The default `column_types` map can be extended in the XLSX file by defining a `column_types` sheet with headings that are column names and a single row beneath that defines the column type for that column name. 

The default `column_types` map consists of:

    {
        _screen_block: 'function',
        condition: 'formula',
        constraint: 'formula',
        required: 'formula',
        calculation: 'formula', // 'assign' prompt and on calculates sheet.
        newRowInitialElementKeyToValueMap: 'formula',
        openRowInitialElementKeyToValueMap: 'formula',
        selectionArgs: 'formula',
        url: 'formula', // external_link prompt
        uri: 'formula', // queries
        callback: 'formula(context)', // queries
        choice_filter: 'formula(choice_item)', // expects "choice_item" context arg.
        templatePath: 'requirejs_path'
    }

Builder uses the `column_types` field in the `specification` object within the `formDef.json` to convert fields (column names) into their appropriate types. This conversion consists of a a full traversal of content from the calculates, settings, choices, queries, and all the survey sheets in the original XLSX file.

Next, for each of the survey sheets, builder creates Backbone instances of the prompt types referenced on those sheets, one instance for each declared prompt. These instances fold the field definitions the user specified in the XLSX file on top of the default values provided by the prompt definitions (and custom prompt definitions), allowing the user to customize the prompt through explicit changes in the XLSX file. These prompt instances are used when rendering the survey.

Lastly, the builder attempts to load:

    /opendatakit/{appName}
         /config/tables/{tableId}/forms/{formId}/customStyles.css

It then attempts to load:

    /opendatakit/{appName}
         /config/tables/{tableId}/forms/{formId}/customTheme.css

Or, if that doesn't exist, it examines the formDef.json to see if there was a `theme` defined on the `settings` sheet of the XLSX file and attempts to load:

    /opendatakit/{appName}
         /config/assets/css/{theme}.css

And, lastly, it examines the formDef.json to see if there was a `font-size` defined on the `settings` sheet of the XLSX file and attempts to set it in the body:

    $('body').css("font-size", fontSize.value);

### Database

The database layer is a fairly thin wrapper around the `odkData` object. 

It doesn’t make sense to delve into the database layer behavior. As much as possible, assume this is a black box.

### Controller

For the controller, we have this flow, starting with controller.startAtScreenPath(). The controller executes the form. It references the operations in the operations[] array and maintains a program counter into that array ( controller.getCurrentScreenPath() -- valid when a screen is being rendered ).

	controller.startAtScreenPath(ctxt, screenPath) {
		var op = operation corresponding to screenPath.
		controller._doActionAt(op);
	}

	controller._doActionAt(op) {
		controller._doActionAtLoop(op);
		// when the above completes, we are 
// given a screen to transition to, or 
// have already produced a pop-up to 
// communicate an error to the user.
if ( screenOp !== null ) {
		controller.setScreenWithMessagePopup(screenOp);
	}
	}

	controller._doActionAtLoop(op) {
	   while () {
		switch ( op._token_type ) {
		case “goto_label”:
			// jump (possibly conditionally)
			// to another operation
			break;
			…
			// other control flow options
			…
		case “assign”:
			// do assignment
			break;
		case “begin_screen”:
			// show screen
			return // this op is the ‘screenOp’ in _doActionAt();
	   }
	}

	controller.setScreenWithMessagePopup(op, options, msg) {
		// set up a 500ms delay timer to render the ‘msg’ pop-up
		// so that the UI can settle on the new page before we 
		// display the message. Otherwise, it might be lost
		// during the rendering of the screen.
setTimeout(function() {
	screenManager.showScreenPopup(m);
            }, 500);
		screenManager.setScreen(op, options);
	}

So when controller.startAtScreenPath() is called with an intended screen, or any operation (whether a screen or an assign or control flow operation), the controller first ‘executes’ the operation program via _doActionAtLoop until it hits a “begin_screen” step, then calls screenManager.setScreen(op, options) 

When the screenManager finishes rendering the page, everything unwinds to the parsequery.changeUrlHash() and landing.setController() is called, which may trigger a controller.opendatakitCallback() callback, should any such callback (from the Java side) be queued for processing.

Controller does more complex processing on a swipe action, or if the back or next button are pressed; in this case, the screenManager will call into controller.gotoNextScreen() or controller.gotoPreviousScreen(). These methods work directly with the prompt to determine whether the user is allowed to leave the current prompt and, for the gotoNextScreen() action, that all required values are supplied and all value constraints are true (these are predicates associated with the prompt).

When a prompt invokes shim.doAction(), to initiate a startActivityForResult intent on the Java side, which leads to a callback via the landing.opendatakitCallback() and then to controller.opendatakitCallback(), which orchestrates getting the prompt to handle the response from this request. 
ScreenManager

The screenManager takes the following actions:

screenManager.setScreen(prompt, ctxt) {
	prompt.onActivate( function() {
		// stop listening for events on current page
		screenManager.prompt.undelegateEvents();
		// render the new page and add to DOM
		screenManager.$previousPageEl = screenManager.$currentPageEl;
screenManager.$currentPageEl = screenManager.renderPage(prompt);
		screenManager.$el.append(screenManager.$currentPageEl);
		screenManager.prompt = prompt;
		screenManager.savedCtxt = ctxt;
		// instruct jQueryMobile to switch to this prompt
$.mobile.changePage(screenManager.$currentPageEl, ...);
});
}
screenManager.renderPage(prompt) {
	var $page = $(‘<div>’);
	// run handlebars template to make screen-level DOM container
	$page.html(screenManager.template());
	// get the DOM area where the prompt will render
	var $contentArea = $page.find(‘.odk-container’);
	prompt.setElement($contentArea);
	prompt.render();
	return $page;
}

// handler for jQueryMobile “pagechange”
screenManager.handlePageChange() {
	var ctxt = screenManager.savedCtxt;
	screenManager.savedCtxt = null;
	// enable prompt’s events
	screenManager.prompt.delegateEvents();
	// remove old page DOM
	screenManager.$previousPageEl.remove();
	ctxt.success();
}

The key workings within screenManager are to:
wait for the screen to activate (onActivate)
render the new screen’s DOM elements, 
trigger jQueryMobile to make this new page the active page
wait until jQueryMobile is done (handlePageChange is called)
enable the event handlers that the new prompt uses
destroy the DOM elements of the old prompt
call the success continuation of the ctxt


  * *ODK Survey* controller actions (details)
  * *ODK Survey* formDef.json structure
