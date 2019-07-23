I am currently planning a design review, a developer release, and an initial public release (1.0).

## Design review

To get early feedback on the design, I am circulating design documents and prototypes to stakeholders in my extended community, and to colleagues with relevant expertise. So far this includes, or may include,
* A small group of Facebook friends with technical backgrounds who are trans, binary, or gender-non-conforming;
* Whitman Communications staff;
* A committee of Whitman students with relevant backgrounds and expertise [what is the committee called? Clarify with Juli]*;
* A Slack organization for trans tech workers*.

*Not yet contacted.

In the spirit of collaboration, all contributions to design and implementation will be acknowledged. To respect contributors' need for safety, acknowledgments may be anonymous. Contributors will be explicitly asked whether they prefer to be acknowledged by name or anonymously.

An important part of assessing usability is eating my own dogfood. Using the extension myself tells me what must not be broken before a developer release.

## Developer release

The developer release is intended as a beta test. Critical features to support design [[commitments]] should be substantively in place. This includes:

### Respect for persons

The goal of this tool is to challenge the practice that gendered pronouns are the default. It is not to impose the singular "they" on everyone. It is important to respect the pronouns of those who have explicitly stated them, including cis persons as well as those who are trans, genderqueer, or non-binary.

* It should not run on domains known to be queer- or trans-dominated ([#33](https://github.com/ProfJanetDavis/degender-the-web/issues/33)).
* Whenever possible, it should not run on pages naming persons who have publicly stated their use of gendered pronouns ([#26](https://github.com/ProfJanetDavis/degender-the-web/issues/26)).
* It should not run on pages that "smell like" queer- or trans-friendly spaces ([#34](https://github.com/ProfJanetDavis/degender-the-web/issues/34)).

This release is important because it will facilitate crowdsourcing additional domains, persons, and keywords to exclude from degendering. The documentation should invite further contributions.

### Transparency

It is important that users understand the behavior of the browser extension.

* It should show which pronouns have been changed, and by elimination, which have not.
* It should indicate that it has modified the text and provide an easy way to restore the original text ([#28](https://github.com/ProfJanetDavis/degender-the-web/issues/28)).
* When it does not replace pronouns, it should explain why not ([#35](https://github.com/ProfJanetDavis/degender-the-web/issues/35)). To show respect for persons, it should not provide a way to override the decision not to replace pronouns.
* It must have a privacy policy ([#17](https://github.com/ProfJanetDavis/degender-the-web/issues/17)).

### Privacy

This extension will not transmit any information that could provide evidence of a user's browsing behavior. In particular,

* No information will be transmitted by the extension;
* All natural language processing will take place within the browser; 
* [Local exceptions](https://github.com/ProfJanetDavis/degender-the-web/issues/36), when implemented, will be stored in a configuration file for this extension, and not in browser cookies which could theoretically be accessed by malicious users or sites.

These policies will be explained in the [privacy policy](https://github.com/ProfJanetDavis/degender-the-web/issues/17). See also [[architecture]].

### Autonomy

* It should have an easy way to restore the original text ([#28](https://github.com/ProfJanetDavis/degender-the-web/issues/28)) when the user wants to see the original pronouns.
* It should be easy to configure local exceptions for pages and sites ([#5](https://github.com/ProfJanetDavis/degender-the-web/issues/5)), and ideally for persons and topics ([#36](https://github.com/ProfJanetDavis/degender-the-web/issues/36)).
* It must not alter user input, whether in forms ([#29](https://github.com/ProfJanetDavis/degender-the-web/issues/29)), on document editing sites such as Google Docs, or on social media sites such as Facebook ([#20](https://github.com/ProfJanetDavis/degender-the-web/issues/20)). The developer release will be important for identifying such sites.

Finally, we must also consider...

### Usability

* It should not run on sites that are technically incompatible ([#7](https://github.com/ProfJanetDavis/degender-the-web/issues/7)). Crowdsourcing will help to identify these sites. A more experienced Chrome extension developer might help me identify the root cause and resolve the issue.
* [Performance issues](https://github.com/ProfJanetDavis/degender-the-web/issues?q=label%3Aperformance) should be addressed.

## Public release

I hope to make this tool go viral. Release 1.0 will include a social media campaign and an "origin story" essay. Advice and assistance from the Communications Office will be of vital importance. 

For a public release, the tool must have a [Web site](https://github.com/ProfJanetDavis/degender-the-web/issues/18) and [icon](https://github.com/ProfJanetDavis/degender-the-web/issues/13). It must be [packaged for the Chrome store](https://github.com/ProfJanetDavis/degender-the-web/issues/19). 

Built-in exception lists should be as robust as possible. It must be possible to configure local exceptions for pages and sites ([#5](https://github.com/ProfJanetDavis/degender-the-web/issues/5)).

For usability and to avoid a flood of problem reports, all known [grammar issues](https://github.com/ProfJanetDavis/degender-the-web/issues/?q=label%3Agrammar) should be resolved to the extent possible.

The documentation should link to an opportunity to [volunteer as a research participant](https://github.com/ProfJanetDavis/degender-the-web/issues/24). This form will simply collect email addresses pending study design. No information about users or usage will be transmitted by default.