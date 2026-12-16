**[Open the prototype](https://openconceptlab.github.io/ocl-openmrs-dictionaries/)**

The page opens on two steps:
- **Step 1, Partner HIV tested,** shows how to read a result, with a short legend.
- **Step 2, Tobacco use status,** shows the round 1 decision: someone adding CIEL's question must choose between it and PIH's. The two choices appear side by side. You can also compare round 1 with the earlier draft.

The other scenarios follow under "More scenarios", then "Try another concept". The address in your browser keeps the scenario and the settings you chose, so you can share a link to exactly what you're looking at.

## The settings

Every rule's settings are in **Rules and settings**, on the right. It's closed until you open it. Each rule is a plain question, with one line on what it means, and the settings start at round 1: the squad's answers, plus the proposals that are still to be checked with the group. A rule round 1 didn't change starts at its draft. The panel says where a proposal is still to be checked. **Reset to round 1** puts every setting back.

Links made before round 1 still open the view they were made for, with the draft settings. Links made since carry `r=1`.

## Reading a result

- **The tree** shows the concept the reference starts from, then its set members and answers, level by level. The PIH and CIEL chips show each concept's source, and the IDs link to the concept in OCL.
- **"PIH's version of CIEL:…"**: PIH has the same concept, so PIH's went in instead of CIEL's (Rule 2). Hover over it to see which source stores the SAME-AS mapping.
- **"answer link moved to PIH's"** (or **"member link …"**): the stored mapping points to the swapped concept, and the dictionary uses it as if it pointed here (Rule 4).
- **"answer link carried over from CIEL's question"**: only the question was swapped, so the dictionary links the replacement to the same answer (Rule 4). Member links read the same way.
- **"OpenMRS loses this link"**: with Rule 4 set to "stay as stored", the stored mapping points to a concept that isn't in the dictionary, so OpenMRS wouldn't link these two concepts.
- **"left out"**: with Rule 2 set to leave the other out, the concept is dropped, along with everything under it.
- **"listed above"**: an expansion contains each concept once, so any later appearance points back to the first.
- **Why, step by step** lists each decision in the order the rules made it.

## Comparing

In **Rules and settings**, *Start from* loads a preset into your settings, and *Compare side by side with* puts one next to them. Concepts that appear on only one side are highlighted.

| Preset | What it is |
| --- | --- |
| Round 1 | The squad's round 1 answers, with Jon's proposal for Rules 2 and 3: the concept someone chooses stays as chosen and brings its own answers, each swapped where PIH has an equivalent |
| Round 1, choosing PIH's version | The same, when the person chooses PIH's version |
| Draft before round 1 | Every rule's draft, as the [[Rules]] page first wrote them |
| OCL today | `$cascade` with `omitIfExistsIn` pointed at the collection: it checks only what the collection already contains, and leaves concepts out rather than replacing them |
| Draft, with CIEL's answers swapped where PIH has them | The draft, with Rule 3 following the referenced concept: the "Follows CIEL" results on [[Scenarios]] |
| Draft, with both sets of answers | The draft, with Rule 3's union |
| Draft, step by step | The draft, with Rule 3's literal step-by-step reading |
| No swapping (no equivalency) | Plain expansion, with no substitution |

## Try another concept

The *Try another concept* tab expands any CIEL or PIH concept, reading live from OCL (PIH and CIEL HEAD) under your current settings.
- **It needs your OCL API token,** which you'll find on your OCL account page. The token stays in the page's memory, goes only to api.openconceptlab.org, and is gone when you reload or close the page. It's never saved in the browser or put in the page's address. Other sites share the github.io address, and could read a saved token.
- **It reads three things per concept:** the concept, its mappings, and the SAME-AS mappings to it from the other source. A large cascade can take a few seconds.

## Limits

- **One reference at a time.** Collections with several references, overlapping references, and exclusions aren't modeled.
- **Two ranked sources,** PIH and CIEL.
- **HEAD repo versions only.**
- **"Only what the collection already has"** (Rule 1) assumes the collection contains nothing else yet.
- **Rule 6 shows only the message** someone would see, not a working "add reference" dialog. When they must choose, *Which one they choose* sets which choice the result shows.
- **"Both" answers and set members** (Rule 3) expands each replacement once. If referenced concepts in different branches resolve to the same replacement, only the first one reached contributes its extra answers and members. Siblings under the same parent are handled. No scenario has this case.

## The data and the code

The five scenarios use a stored copy of their concepts and mappings, read from OCL. The page footer shows when it was taken.

The code is in the [repository](https://github.com/OpenConceptLab/ocl-openmrs-dictionaries), and its README explains how to refresh the data and run the tests. The tests check each scenario's draft results (on [[Rules]]), the "Follows CIEL" results (on [[Scenarios]]) and the round 1 results for scenarios 3, 4 and 5. A new rule option goes into `RULES` in `app/engine.js`, with a test.
