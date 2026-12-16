---
title: "Five EHDS guides, one validator: running Matchbox at the Nordic Hackathon 2026"
date: 2026-12-15
author: Vadim Peretokin
github: vadi2
summary: "At the Nordic Hackathon 2026 in Stockholm, Provbana used Matchbox to validate submissions against all five EHDS priority category guides plus the Swedish base profiles, with a live leaderboard scoring the teams. In this guest article, Vadim Peretokin describes how it was set up, what the validator caught in the guides themselves and what he would do differently."
tags: [validation, ehds, eps, connectathon]
matchbox: "4.1.14"
---

<!--
The text is final and approved by the author: only check and build.
-->

*Guest article by [Vadim Peretokin](https://vadimperetok.in/), software architect specialising in healthcare informatics*

At the [Nordic Hackathon 2026](https://nordichackathon2026.blogs.dsv.su.se/) in Stockholm, organised by Stockholm University and Karolinska Institutet and supported by Health Data Sweden, I ran the European Health Data Space (EHDS) track and built [Provbana](https://github.com/vadi2/Provbana), a gamified HL7® FHIR® hackathon platform for the event. Teams registered and submitted EHDS FHIR document bundles, Matchbox validated them live, and a leaderboard kept score. Submitting a bundle returned a verdict in seconds, and each company's best document was published so the other teams could fetch it, load it into their own system and see how the data came across.

![The Provbana leaderboard, here with demo data](/assets/img/blog/2026/matchbox-nordic-hackathon/01-leaderboard.png)

*The leaderboard, shown here with demo data. A valid European Patient Summary scores points for each section and resource it carries, and documents in the other EHDS categories show up as bonus badges.*

![A submission that is not valid yet](/assets/img/blog/2026/matchbox-nordic-hackathon/02-submit.png)

*What a team sees after submitting: Matchbox's findings grouped by message, with the profiles that raised them and a link to the line in the bundle.*

## Did the game work?

Twelve teams took part, and eleven of them got a valid European Patient Summary onto the board over 143 submissions in three days. The scoring rewarded each section and resource a document carried, so teams kept going after their first valid bundle, and six of them also submitted a Hospital Discharge Report or a Laboratory Report for the bonus. One team had its submissions scheduled to go in the moment the board opened, at 4 in the morning Stockholm time, and finished the event in first place. Some teams iterated a lot - one went through 40 submissions on the way to a valid document - which is exactly the loop a live validator is meant to shorten. The final results are available online as a read-only [archive](https://hackathon2026.vadimperetok.in/).
## Loading five EHDS guides together

Matchbox loaded all five EHDS priority category guides together with the Swedish national base profiles:

- European Patient Summary - `hl7.fhir.eu.eps` `1.0.0-ballot`
- Laboratory Report - `hl7.fhir.eu.laboratory` `2.1.0`
- Medication Prescription and Dispense - `hl7.fhir.eu.mpd` `1.0.0`
- Imaging Report - `hl7.fhir.eu.imaging` `1.0.0-ballot`
- Hospital Discharge Report - `hl7.fhir.eu.hdr` `1.0.0`
- HL7 Sweden base profiles - `hl7se.fhir.base` `1.1.0`

EPS was the main track, while the other four EHDS priority categories were accepted as a bonus and kept second-class on purpose. Across those guides, three different versions of `hl7.fhir.eu.base` had to be loaded because of their dependencies - `2.0.0-ballot` for imaging, `2.0.0` for EPS and `2.0.1` for laboratory and HDR - and Matchbox loaded them side by side without complaint.

The package list was a plain `matchbox.yaml` read once at boot:

```yaml
hapi:
  fhir:
    implementationguides:
      eps:
        name: hl7.fhir.eu.eps
        version: 1.0.0-ballot
      lab:
        name: hl7.fhir.eu.laboratory
        version: 2.1.0
```

Once dependencies were resolved, Matchbox held roughly 40 packages.

## Keeping the validator warm

The first time Matchbox validates against a guide, it compiles that guide and everything it depends on into a validation engine, which took between 26 and 135 seconds per document type on the event server. Making the first team to submit an imaging report wait that long would have been a poor experience, so Provbana validated once against every document type straight after deploy, and from then on validation took well under a second. The engines did not stay compiled, though - after roughly 75 minutes without use they were dropped again - so a small loop repeated the warm-up every 20 minutes for the whole event.

After the event Oliver Egger pointed out that none of this was needed. Matchbox has a setting for exactly this case, [`matchbox.fhir.context.igsPreloaded`](https://ahdis.github.io/matchbox/reference/configuration/), which takes a list of `name#version` guides, creates their engines at startup and keeps them in memory:

```yaml
matchbox:
  fhir:
    context:
      igsPreloaded:
        - hl7.fhir.eu.eps#1.0.0-ballot
        - hl7.fhir.eu.laboratory#2.1.0
        - hl7.fhir.eu.mpd#1.0.0
        - hl7.fhir.eu.imaging#1.0.0-ballot
        - hl7.fhir.eu.hdr#1.0.0
```

With that in place, startup takes the compile time once and both the deploy-time warm-up and the loop can go.

## What the validator caught in the guides

Validating the guides' own published examples turned up problems in the guides themselves rather than in participant bundles, which is worth knowing if you use them.

In `hl7.fhir.eu.imaging` `1.0.0-ballot`, both published example bundles put the `event-basedOn` extension on the `Composition`, which the `CompositionEuImaging` profile does not allow. Deleting that one extension makes the example validate cleanly, so the profile itself is fine and a correctly built imaging report does pass.

We kept `hl7.fhir.eu.hdr` out of the platform while it was at `0.1.0-ballot`, because it bound `Encounter.status` to the R4 codes without a version, which let the R5 CodeSystem from `hl7.fhir.uv.xver-r5.r4` shadow them, so the `"finished"` value a conformant report carries got a hard error. Release `1.0.0` pins the value set to `encounter-status|4.0.1`, and with that release all five of its published example bundles validate with no errors.

## If you run one of these yourself

- Pin the Matchbox image version before the event and test every guide's published examples against it.
- List every guide you validate against in `igsPreloaded`, so no participant pays for compiling an engine.
- Keep validation capacity apart from the rest of the service, and gzip `OperationOutcome` responses since they get large.

## Links

- Provbana, open source under the MIT licence: [github.com/vadi2/Provbana](https://github.com/vadi2/Provbana)
- Final results archive: [hackathon2026.vadimperetok.in](https://hackathon2026.vadimperetok.in/)
- Nordic Hackathon 2026: [nordichackathon2026.blogs.dsv.su.se](https://nordichackathon2026.blogs.dsv.su.se/)
- Matchbox: [github.com/ahdis/matchbox](https://github.com/ahdis/matchbox)
- Vadim Peretokin: [vadimperetok.in](https://vadimperetok.in/)

Thanks to ahdis for building and maintaining Matchbox, which made validating all six packages in one place straightforward.
