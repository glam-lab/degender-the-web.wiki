_Warning: Linked documentation is written for a technical audience._

## Platform

This system is a [Chrome extension](https://developer.chrome.com/extensions/) and specifically a [content script](https://developer.chrome.com/extensions/content_scripts). 

These tutorials are recommended for getting started with Chrome extension development:
* [Getting Started Tutorial](https://developer.chrome.com/extensions/getstarted)
* [Debugging Extensions](https://developer.chrome.com/extensions/tut_debugging)

The code in the ```src``` directory is organized using ES6 modules. Following the pattern given [here](https://medium.com/@otiai10/how-to-use-es6-import-with-chrome-extension-bd5217b9c978), [```content.js```](https://github.com/ProfJanetDavis/degender-the-web/blob/master/src/content.js) is a stub which loads the ```main()``` function from the module [```main.js```](https://github.com/ProfJanetDavis/degender-the-web/blob/master/src/main.js).  

In service of transparency, data used by the system is self-documenting wherever possible.  Data files are located in the ```data``` directory. A [```Makefile```](https://github.com/ProfJanetDavis/degender-the-web/blob/master/Makefile) invokes the C preprocessor to include JSON-formatted configuration data in source files named ```*.pp.js``` .

Any local configuration will be stored [as recommended](https://developer.chrome.com/extensions/options) through the [chrome.storage.sync API](https://developer.chrome.com/extensions/storage).

This software is distributed through the [Chrome Web Store](https://developer.chrome.com/webstore/publish).

## Text manipulation 

The Javascript natural language processing (NLP) engine [Compromise](https://github.com/spencermountain/compromise) is used for [pattern matching with part of speech tags](https://observablehq.com/@spencermountain/compromise-match-syntax?collection=@spencermountain/nlp-compromise) as well as text manipulation. See also [API documentation](https://observablehq.com/@spencermountain/compromise-api?collection=@spencermountain/nlp-compromise). 

Though Compromise is [designed to be fast](https://observablehq.com/@spencermountain/compromise-performance?collection=@spencermountain/nlp-compromise), loading text into the Compromise NLP engine comes at a considerable computational cost, greater than any particular match or replacement. Therefore, [native JavaScript regular expressions](https://www.w3schools.com/jsref/jsref_obj_regexp.asp) are used to decide whether to incur the cost of NLP on individual text nodes.

Ideally the system would use a Compromise plug-in for tagging. However, according to the chief developer, [that never really worked out](https://github.com/spencermountain/compromise/issues/599). He has offered to make pronoun tagging more robust in v12.

## Testing

End-to-end tests are provided in the file [test.html](https://github.com/glam-lab/degender-the-web/blob/master/test.html). If Chrome is your default browser, view this page by running `make test-e2e`.

Automated testing is [underway](https://github.com/glam-lab/degender-the-web/issues/2). Tests are written using the [Mocha](https://mochajs.org/) test framework and the [Chai](https://www.chaijs.com/) assertion engine. The current "test driver" is [Mocha in the browser](https://medium.com/dailyjs/running-mocha-tests-as-native-es6-modules-in-a-browser-882373f2ecb0).  Run with `make test`, which first starts a web server and then opens `mocha/index.html` in Chrome.

Test scripts should be placed in the `test` directory and imported in `mocha/run.js`. This [Mocha tutorial](https://blog.logrocket.com/a-quick-and-complete-guide-to-mocha-testing-d0e0ea09f09d/) may be useful for writing new tests. If the test page comes up blank, [check for syntax errors](https://developer.chrome.com/extensions/tut_debugging).

See [#71](https://github.com/glam-lab/degender-the-web/issues/71) for documentation of issues with the current test setup and possible alternatives.
