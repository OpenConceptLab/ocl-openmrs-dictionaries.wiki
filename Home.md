The goal is to make collection-based dictionary management in OCL v3 usable for the average OpenMRS implementer. Many of the capabilities are already in place. They now need to be packaged into intuitive workflows, along with the missing capabilities we identify.

This wiki is the working document for that effort, and it replaces the earlier Google Docs ([[Sources and history|Sources-and-History]]). Anyone invited as a collaborator can edit it.

## Where things stand (November 2026)

- Five [[Scenarios]] describe how a dictionary should expand when its concepts have equivalents in a higher-ranked source.
- Six draft [[Rules]] resolve each scenario to a single expansion. Each rule lists the alternatives still under review.
- In the [equivalency rules prototype](https://openconceptlab.github.io/ocl-openmrs-dictionaries/), you can switch each rule's options and see the result, for the five scenarios or for any CIEL or PIH concept.
- **The squad reviews the rules in rounds, a scenario or two at a time.** Round 1 (25 November) covered scenarios 1 and 3. Round 2 takes scenario 4, Visit diagnoses. Outcomes are on [[Open questions|Open-Questions]].
- **Round 1 in brief:** the swap in scenario 1 is right. Someone adding a concept that has an equivalent must choose which one to add. Still to check with the group: the concept they choose stays as chosen and brings its own answers, each swapped where PIH has an equivalent.

## Use cases

1. Building a concept dictionary mainly from CIEL, with some concepts in my own custom source.
2. Adapting an implementation guide (IG) to use the equivalent concepts in an implementation's dictionary.
3. Publishing content, for example to share it with another implementation.

## Focus areas

1. **Equivalency-aware expansion** (the current focus)
2. A workflow to improve how a collection's references are modeled, so the collection stays maintainable
3. Happy-path workflows for managing a collection-based dictionary
4. Concept customizations

The work builds on real collections. For example, the openmrs org's [DeathCause collection](https://app.v3.openconceptlab.org/#/orgs/openmrs/collections/DeathCause/11/versions) has a few concepts from two sources.

## Pages

| Page | What's on it |
| --- | --- |
| [Background](Background) | Why collections, and why equivalency is the hard part |
| [Definitions](Definitions) | Dictionary, ranked list, equivalency, and the other terms used here |
| [Scenarios](Scenarios) | The five scenarios, with their concepts and results |
| [Rules](Rules) | The six draft rules, their alternatives, and how they resolve each scenario |
| [Requirements](Requirements) | The ranked list, equivalency and milestones |
| [Open questions](Open-Questions) | Decisions still to make, and cases the scenarios don't cover |
| [Prototype](Prototype) | How to use the prototype and read its results |
| [Data notes](Data-Notes) | What OCL's data shows about the scenarios |
| [Sources and history](Sources-and-History) | The documents this wiki replaces |

## How to take part

Edit any page, or comment on the tracking ticket, [OpenConceptLab/ocl_issues#2972](https://github.com/OpenConceptLab/ocl_issues/issues/2972). To propose a different rule, edit its draft on [[Rules]] and say which scenarios it changes. If the prototype has the option, link to it with that option selected: the link keeps the options you chose.
