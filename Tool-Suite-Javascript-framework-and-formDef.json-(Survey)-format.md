# Javascript Structure

This document is accurate as of rev 210, July 6, 2017.

## Injected Interfaces

The Java framework on the Android device injects two Java interfaces (odkCommonIf and odkDataIf) into both *ODK Tables* and *ODK Survey* WebKits. Additionally, it injects one additional Java interface into each: `odkSurveyStateManagement` into *ODK Survey* WebKits, and `odkTablesIf` into *ODK Tables* WebKits.

Within the Javascript, it is expected that all interactions with these interfaces will be done through wrapper objects. Specifically, for *odkCommonIf* and *odkDataIf*, Javascript programmers would invoke methods on the classes defined in

    system/js/odkCommon.js
    system/js/odkData.js

The *ODK Survey* interface is invoked within the Javascript that implements the survey presentation and navigation logic and should not be directly called by form designers.

The *ODK Tables* interface is interacted with via the 

    system/js/odkTables.js

wrapper. This mostly invokes `odkCommon` to perform its actions.

### odkCommon.js

This creates a window.odkCommon object that wraps calls to the injected odkCommonIf Java interface. When loaded inside the App Designer, it also creates a mock implementation of the injected interface.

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

The explicit session variable interfaces (`odkCommon.getSessionVariable(elementPath)` and `odkCommon.setSessionVariable(elementPath, value)`) provide a mechanism to preserve the state of a webpage within the Java Activity stack so that no matter how nested the call stack to external applications becomes, it can be unwound and the state of the webpage recovered. Similarly, the invoking of arbitrary intents and the retrieving of their result intent status and bundles provides direct access to Android's native inter-operation capabilities from within the WebKit.  This interface is used within *ODK Survey* for media captures. The internal methods that accomplish this are in `system/survey/js/odkSurvey.js`.

### odkData.js

This creates a window.odkData object that wraps calls to the injected odkDataIf Java interface. When loaded inside the App Designer, a mock implementation of the injected interface is loaded that uses the W3C SQL non-standard to emulate the injected interface's capabilities.

This class provides support for asynchronous interactions with a SQL database (internally, this is implemented via a SQLite database).

The interaction to get the active user's roles would be:

    var successFn = function( resultObj ) {
      // do success handling
    };
    //
    var failureFn = function( errorMsg) {
      // errorMsg is just the 
      // do failure handling
    };
    //
    // make the asynchronous request
    odkData.getRoles(successFn, failureFn);

If the request failed, the `errorMsg` is the message returned from within the Java layer. This is typically the `getMessage()` of an exception. 

Otherwise, the `resultObj` returned contains information about the outcome. This object is a wrapper object with accessor methods defined [here](https://github.com/opendatakit/app-designer/blob/development/app/system/js/odkData.js#L349) 

NOTE: 
 1. the color information is only present within *ODK Tables*. It is not computed and returned within *ODK Survey*.
 1. the display names will need to be localized before use. See the APIs provided by `odkCommon`.

## Configuration File Structure

This is also detailed in the user-level documentation. The tool suite stores its configuration and data files on the SDCard in a directory structure rooted at `opendatakit`. The directories underneath this are *application names* and provide isolation of data and configuration from one user-defined application to the next. By default, the *application name* used when launching one of the tools is `default`. Underneath this are 4 top-level directories:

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
                tables.init -- identifies csv files to process during initialization
                /csv/{tableId}[.{qualifier}].csv
                /csv/{tableId}/instances/{cleanrowId}/{row-level-attachment-files}
                ...
                /framework/frameworkDefinitions.js -- locales and shared translations 
                /framework/forms/framework/framework.xlsx   -- XLSX file (shared translations)
                /framework/forms/framework/formDef.json    -- JSON file created from XLSX
                                                              only used in App Designer
            /tables
                /{tableId}/definition.csv  -- defines the data model of the table
                /{tableId}/properties.csv  -- properties of the tableId
                /{tableId}/forms/{formId}/{formId}.xlsx   -- XLSX file defining form
                /{tableId}/forms/{formId}/formDef.json    -- JSON file created from XLSX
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
            /js/mock/... -- mock interfaces used in App Designer
            /tables/js/odkTables.js -- thin wrapper for odkTables functionality
            index.html -- *ODK Survey* top-level HTML
            /lib/...  -- 3rd party libraries used by *ODK Survey*
            /survey/js/... -- *ODK Survey* javascript
            /survey/templates/... -- *ODK Survey* handlebars templates
        /output     - holds logging files, exported data
        /permanent  - available to 3rd party integrators for locally provisioned content (e.g., map tiles)

## *ODK Tables* files

*ODK Tables* does not impose any structure to the HTML files a user may write. While the `odkDataIf` and `odkCommonIf` interfaces will always be injected into the WebKit, it is up to the user whether or not they make use of them. A typical HTML file might be as follows:

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
    <html>
        <head>
            <meta name="viewport" content="width=device-width, initial-scale=1.0" />
            <link href="../../../assets/css/example.css" type="text/css" rel="stylesheet" />
            <script type="text/javascript" src="../../../assets/commonDefinitions.js"></script>
            <script type="text/javascript" src="../../../assets/libs/jquery-3.2.1.js"></script>
            <script type="text/javascript" src="../../../../system/js/odkCommon.js"></script>
            <script type="text/javascript" src="../../../../system/js/odkData.js"></script>
            <script type="text/javascript" src="../../../../system/tables/js/odkTables.js"></script>
        </head>
        <body>
            <script type="text/javascript" src="../js/example.js"></script>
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

The typical *ODK Tables* HTML file will 
In general, 
## Calling Contexts (ctxt)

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

The append() function on the context enables you to append a log record to the context. The baseContext’s success() and failure(msg) methods both cause the accumulated log messages to be written via the shim.log(). On Chrome, the log message is suppressed (you can change this behavior in shim.js). On Android, it is written to the /odk/js/logging directory and emitted in the system log.

The ‘seq:’ and ‘seqAtEnd:’ values emitted in these logs are useful for understanding what events are processed concurrently within the javascript. ‘seq’ is the sequence number of this context, and ‘seqAtEnd’ is the sequence number of the newest context in-process at the time this context completes.

Note that when interacting with other asynchronous frameworks, it is easy to convert from ctxt-based style to the success/failure function style:

   fwk.action( function() { ctxt.success(); }, function() { ctxt.failure(); } );

Finally, these calling contexts are very similar to javascript promises. However, within the *ODK Survey* javascript, the typical construction is to insert processing steps before taking the success or failure action of the calling context. In contrast, with promises, the typical construction is to append processing steps.

## Javascript Files and Functions

The html file of interest is in app/framework/index.html  That file is the one loaded by ODK Survey into the webkit, and it kicks off all processing.  In general, the URL loaded into the WebKit contains no query parameters, but does contain a hash fragment that specifies the form definition to be processed.  A typical URL will be:

http://localhost:8635/survey/framework/index.html#formPath=../tables/example/forms/exampleForm&instanceId=uuid%3A0aeffc37-20e6-47c7-bf09-f1732733dd...

I.e., the index.html is loaded, and the hash fragment specifies the form to process via the formPath (in this case, the example form), the instanceId of the submission being revised, and then additional arguments are supplied, including a refId that tracks reloads of the WebKit and a screenPath of the page to display within this form.  The tableId holding the data for the instance is identified by the directory name after the ../tables/ in the formPath.

The javascript files of interest are those in the app/framework/survey/js directory. 
Listed alphabetically, these are:

builder 	responsible for reading the formDef.json and initializing the controller with the list of prompts in the survey. 
controller	handles the logic for moving from one prompt to the next; this includes pre and post actions and performing the validation logic.
database	Handles the interactions with the dbif access layer to the database. This also constructs and maintains the in-memory model description holding the form definition and the instance’s data and of the structure of the table in which it is stored.
databaseSchema  contains the database table definitions and the standard CRUD constructions for interacting with the database.
databaseUtils  contains utililty functions for transforming between the database storage strings and the javascript reconstructions in the model.
dbif	A shim layer above the asynchronous W3C SQL database. In the ApplicationDesigner, this goes directly to the W3C SQL implementation; in ODK Survey, this interface is replaced by a Java implementation.
formulaFunctions	common functions accessible from the user's Javascript eval environment (for use within their formulas).
handlebarsHelpers	Handlebars helper functions for use within handlebars templates. These are invoked via {{helperFunction arg1}} or {{helperFunction arg1 arg2}} within the handelbars templates.
jqmConfig	Configuration settings for jQueryMobile. The settings are applied once jQuery has been loaded.
landing	acts as a single-request queue for the opendatakitCallback javascript function invoked from the Java side. If the WebKit is still being loaded (i.e., the form definition is still being parsed and initialized), we can still issue a Java call to the javascript (just one). It avoids having to detect the condition, queue the request, and wait on the Java side (e.g., during screen rotations). The queued request is retrieved when the controller becomes active.
main	The javascript that is loaded by requirejs via index.html. This defines the requirejs configuration, waits for various components to load, sets up a hashchange handler, and does processing that eventually results in parsequery.parseParameters() to be invoked.
opendatakit	This is a random collection of methods that don't quite belong anywhere. Some of these cache and wrap requests to the shim, some access the mdl for values.
parsequery	Responsible for parsing the hash fragment and triggering the building of the form, the triggering the initialization of the data table, changing of the viewed page, etc.  Handles hashchange events which can cause a change in any of these.
prompts	The core set of prompts defined by the ODK javascript.  The first of these, base defines the basic operation of a prompt.
promptTypes	Due to the way requirejs works, this defines an empty object into which the prompts (above) are inserted. 
screenManager	Handles the rendering of a screen, including any please-wait or other in-progress notifications, and the events that initiate actions on that screen (e.g., change language, swipe left/right, back/forward button clicks).  Many of those actions invoke methods on the controller to complete.  Note that rendering of the prompts within a screen prompt (equivalent to an ODK Collect field-list) are handled within the definition of a screen prompt -- see the prompts javascript for how that is done. There is only one prompt managed by the screenManager.
screens	The core set of screen renderers defined by the ODK javascript. This includes the templating screen for customized layouts and the standard screen renderer.
screenTypes	Due to the way requirejs works, this defines an empty object into which the screens (above) are inserted.
shim	The API implemented by the ODK Survey WebKit. This file provides stub implementations of this API when run within a Chrome browser.
Initialization Sequence
The index.html file explicitly loads these script files:
shim.js 	(the API object that Java overrides within a WebKit)
dbif.js		(the API object for the database that Java overrides within a WebKit)
landing.js 	(landing object to work around start-up timing issues)
require.js, specifying that main.js be loaded.

The relatively rapid loading of index.html very quickly presents ‘Please wait...’ to the user.

Main

The main.js file declares the interdependencies among the various javascript frameworks. It relies on requirejs for package dependency management and loading. The code first loads jquery then sets up a callback for the completion of jquerymobile loading, and triggers the loading of JQueryMobile. (NOTE: we are reworking this to use Bootstrap and eliminate JQueryMobile).  Once these frameworks are loaded, we load the ODK framework via:

require(['opendatakit', 'database','parsequery','builder', 'controller', 'd3', 'jqueryCsv'],
 function(...) {...})

Once the ODK frameworks has loaded, the body of the function is executed. The body then initializes the parsequery object (needed to avoid circular references):

parsequery.initialize(controller,builder);

And then either triggers a reload via setting window.location.hash, or initiates a database purge followed by a reload (this is only done within ApplicationDesigner), or initiates the parsing of the specified formDef via:

parsequery.changeUrlHash(ctxt);
Parsequery

parsequery has two main entry points. The first:

parsequery.changeUrlHash() {
	parsequery._parseParameters();
	// when complete:
	landing.setController();

parses the formDef and calls landing to initiate the processing of data callbacks from the Java layer. The second is _prepAndSwitchUI, it is called within changeUrlHash() and also by the controller when navigating into a specific instanceId within a form.

parsequery._parseParameters(ctxt) has the following flow (accomplished with many asynchronous processing steps -- arguments are omitted):

	parsequery._parseParameters() {
		if ( !sameForm ) {
			controller.reset( function() {
// webpage now displays ‘Please wait...’
			parseQuery._parseFormDefFile();
		});
		} else {
			parseQuery._parseQueryParameterContinuation();
		}
	}

	parseQuery._parseFormDefFile() {
		requirejs( ‘formDef.json’, function() {
			parseQuery._parseQueryParameterContinuation();
		})
	}
	parseQuery._parseQueryParameterContinuation() {
		if ( !sameTable ) {
			controller.reset( function() {
// webpage now displays ‘Please wait...’
			database.initializeTables(function() {
				// tableid is constructed and metadata saved
				builder.buildSurvey( function() {
					// controller initialized with prompts
					parseQuery._prepAndSwitchUI();
				});
			});
			});
		} else if ( !sameForm ) {
			controller.reset( function() {
// webpage now displays ‘Please wait...’
			builder.buildSurvey( function() {
				// controller initialized with prompts
				parseQuery._prepAndSwitchUI();
			});
			});
		} else if ( !sameInstance ) {
			controller.reset( function() {
// webpage now displays ‘Please wait...’
			parseQuery._prepAndSwitchUI();
			});
		} else {
			parseQuery._prepAndSwitchUI();
		}
	}
	parseQuery._prepAndSwitchUI() {
		database.initializeInstance( function() {
			controller.startAtScreenPath(ctxt, screenPath);
		});
	}

From this flow, you can see that the rough sequence of flow is:
controller.reset() is called to display ‘Please wait...’
database.initializeTables() uses the raw formDef.json file to construct the backing table for the tableId and persist metadata about that tableId. 
builder.buildSurvey() processes the raw formDef.json file to construct the prompts array for the form (including turning user-specified constraint equations and functions into javascript functions) and initialize controller with that prompts list.
database.initializeInstance() creates the initial (largely empty) row of an instanceId (if it is new) and reads the data for the instanceId from the database, sets the current instance id and populates the mdl with the values for that instance id.
controller.startAtScreenPath() is called to direct the javascript to display the requested screen.  
landing.setController() is called to initiate the processing of any Java data callbacks (e.g., responses from intents).

NOTE: in general, there will always be 2 calls to database.initializeInstance() during a page change and this may cause slowness. It is unclear whether this is a big slowdown, or tolerable.  We may revisit this once we eliminate the use of JQueryMobile. At the moment, that framework adds 1-3 seconds to the page-advance delay when compared to Bootstrap.
Builder
It doesn’t make sense to delve into the builder layer behavior. As much as possible, assume this is a black box.
Database
It doesn’t make sense to delve into the database layer behavior. As much as possible, assume this is a black box.
Controller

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


