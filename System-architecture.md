_Warning: Linked documentation is written for a technical audience._

## Platform

This system is a [Chrome extension](https://developer.chrome.com/extensions/) and specifically a [content script](https://developer.chrome.com/extensions/content_scripts). 

## Text manipulation

The Javascript natural language processing (NLP) engine [Compromise](https://github.com/spencermountain/compromise) is used for [pattern matching with part of speech tags](https://observablehq.com/@spencermountain/compromise-match-syntax?collection=@spencermountain/nlp-compromise) as well as text manipulation. See also [API documentation](https://observablehq.com/@spencermountain/compromise-api?collection=@spencermountain/nlp-compromise). 

Though Compromise is [designed to be fast](https://observablehq.com/@spencermountain/compromise-performance?collection=@spencermountain/nlp-compromise), loading text into the Compromise NLP engine comes at a considerable computational cost, greater than any particular match or replacement. Therefore, [native JavaScript regular expressions](https://www.w3schools.com/jsref/jsref_obj_regexp.asp) are used to decide whether to incur the cost of NLP on individual text nodes.

Ideally the system would use a Compromise plug-in for tagging. However, according to the chief developer, [that never really worked out](https://github.com/spencermountain/compromise/issues/599). He has offered to make pronoun tagging more robust in v12.