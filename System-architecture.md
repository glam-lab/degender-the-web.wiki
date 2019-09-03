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

All automated tests are written using the [Mocha](https://mochajs.org/) test framework and the [Chai](https://www.chaijs.com/) assertion engine, preferring [BDD style](https://www.chaijs.com/api/bdd/). 

A web server is required for all tests: `npm run server`. Supporting HTML pages are found in [`test/html`](https://github.com/glam-lab/degender-the-web/tree/master/test/html).

### Unit tests

Unit tests are found in [`test/unit`](https://github.com/glam-lab/degender-the-web/tree/master/test/unit) and run with `npm run unittest`.

To support the use of ES6 modules in the source code, tests are driven through [Mocha in the browser](https://medium.com/dailyjs/running-mocha-tests-as-native-es6-modules-in-a-browser-882373f2ecb0). 
See [`test/html/unittest.html`](https://github.com/glam-lab/degender-the-web/blob/master/test/html/unittest.html). 
CLI testing is accomplished with [mocha-headless-chrome](https://github.com/direct-adv-interfaces/mocha-headless-chrome/blob/master/README.md).

### End-to-end tests 

End-to-end tests are found in [`test/e2e`](https://github.com/glam-lab/degender-the-web/tree/master/test/e2e) and run with `npm run e2e-test`. This is [work in progress](https://github.com/glam-lab/degender-the-web/issues/85).

End-to-end tests run directly through `mocha`, using [Puppeteer](https://developers.google.com/web/tools/puppeteer/) to drive the browser. [This tutorial](https://medium.com/@ankit_m/ui-testing-with-puppeteer-and-mocha-part-1-getting-started-b141b2f9e21) was helpful for getting started. 

These automated tests are not _quite_ end-to-end. Rather than running the Chrome extension, each HTML page used for testing must manually load `src/main.js` and run `main()`. One general-purpose example is `test/html/e2e-helper.html`, which takes the contents of a query string and displays them in the page body.

### Manual tests

Manual tests can be found in [`test/html/manual.html`](https://github.com/glam-lab/degender-the-web/blob/master/test/html/manual.html) and, if Chrome is your default web browser, opened with `npm run manual-test`.
