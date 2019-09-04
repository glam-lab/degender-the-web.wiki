All automated tests are written using the [Mocha](https://mochajs.org/) test framework and the [Chai](https://www.chaijs.com/) assertion engine, preferring [BDD style](https://www.chaijs.com/api/bdd/). 

All tests are located in the [`test`](https://github.com/glam-lab/degender-the-web/tree/master/test) directory.

A web server is required for all tests: `npm run server`. Supporting HTML pages are found in [`test/html`](https://github.com/glam-lab/degender-the-web/tree/master/test/html).

# Unit tests

Unit tests address the behavior of particular functions, including corner and edge cases. 
However, they are not stubbed or mocked to eliminate dependencies between functions.

Unit tests are found in [`test/unit`](https://github.com/glam-lab/degender-the-web/tree/master/test/unit) and run with `npm run unittest`.

To support the use of ES6 modules in the source code, tests are driven through [Mocha in the browser](https://medium.com/dailyjs/running-mocha-tests-as-native-es6-modules-in-a-browser-882373f2ecb0). 
See [`test/html/unittest.html`](https://github.com/glam-lab/degender-the-web/blob/master/test/html/unittest.html). 
CLI testing is accomplished with [mocha-headless-chrome](https://github.com/direct-adv-interfaces/mocha-headless-chrome/blob/master/README.md).

# End-to-end tests 

End-to-end tests address user-visible content and behavior, focusing on "happy paths". 
Grammatical test cases are also handled here, as this is the cleanest way to access the text the user sees on the screen.

End-to-end tests are found in [`test/e2e`](https://github.com/glam-lab/degender-the-web/tree/master/test/e2e) and run with `npm run e2e-test`. This is [work in progress](https://github.com/glam-lab/degender-the-web/issues/85).

End-to-end tests run directly through `mocha`, using [Puppeteer](https://developers.google.com/web/tools/puppeteer/) to drive the browser. [This tutorial](https://medium.com/@ankit_m/ui-testing-with-puppeteer-and-mocha-part-1-getting-started-b141b2f9e21) was helpful for getting started. 

These automated tests are not _quite_ end-to-end. Rather than running the Chrome extension, [the HTML page used for testing](https://github.com/glam-lab/degender-the-web/tree/master/test/html/e2e-helper.html) must manually load `src/main.js` and run `main()`.

# Manual tests

Of course, the ultimate test is whether the extension behaves as expected in use on real web pages.

Suggested pages to view are linked from the file [`test/html/manual.html`](https://github.com/glam-lab/degender-the-web/blob/master/test/html/manual.html). If Chrome is your default web browser, this page can be opened with `npm run manual-test`.