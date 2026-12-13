# Governing an Agent Leadership Team: Guardrail, Kill-Switch, and Liveness Patterns from a One-Human Autonomous Organization

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22683647.svg)](https://doi.org/10.5281/zenodo.22683647) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Preprint by Justin Bartak, Orbyt Labs (Purecraft LLC). Published 2026-09-03.

Author: Justin Bartak, ORCID [0009-0005-2615-3624](https://orcid.org/0009-0005-2615-3624), Wikidata [Q139551829](https://www.wikidata.org/wiki/Q139551829). Organization: Orbyt Labs, Wikidata [Q139551916](https://www.wikidata.org/wiki/Q139551916), https://www.orbytlabs.ai.

Version 1.0.2, content revised 2026-09-18. This version numbers this summary record, not the paper. The paper's DOI below is the deposited version; a new version of this record does not mint a new DOI.

Canonical page: https://www.orbytlabs.ai/research/agent-leadership-governance

Part of Orbyt Labs Research: https://github.com/orbytlabs-ai/ai-agent-research

## Identifiers

- DOI: https://doi.org/10.5281/zenodo.22683647
- Concept DOI (all versions): https://doi.org/10.5281/zenodo.22683646
- Zenodo record: https://zenodo.org/records/22683647
- PDF: https://www.orbytlabs.ai/research/agent-leadership-governance/agent-leadership-governance.pdf

## Abstract

Half of the documented engineering failures at one company running an agent organization, 33 of 66 in a single-rater, agent-coded corpus, were failures of its own instruments: tests, guards, gates or metrics that could not fail, could not see, or measured a proxy. We operate the organization studied: twelve named seats, nine running a language model, hold a reporting, proposing and publishing cadence under one accountable human. The corpus (`public/failure-corpus.json`, 2026-09-02) spans 2026-06-09 to 2026-09-02 with eleven undated items; 42 of 66 carry a named countermeasure, and verification gaps are the largest class at 33.

The ledger (`public/autonomy-ledger.json`, 2026-09-02) records 65 seat runs over six weeks, 2026-07-21 to 2026-09-01, at 84.6 percent completion, six of the 55 completions being panel-written observer rows; the frozen 80.0 percent baseline shares its 30 rows, and the 4.6-point gap is within two runs' movement. Forty-five decisions went to an append-only log (`docs/org/decision-log.md`); the organization kill switch was pulled once, on 2026-08-20. The corpus has no agent-failure class and one rater assigned every class, so the share is exploratory rather than a comparison.

The design law that survived is positive observation: a control is live only when its refusal has been observed, and a monitor that could not look reports NOT OBSERVED rather than clean. That verdict is printed; at the layer that escalates, a monitor that could not look and one that saw health are the same event. We contribute a three-tier guardrail model, positive-observation liveness, the published corpus, ten design principles, and a retrofit checklist.

## Key findings

**Half of the documented failures were failures of the instruments.** Of 66 failures in the corpus read on 2026-09-02, 33 are verification gaps: tests, guards, gates or metrics that could not fail, could not see, or measured a proxy. The corpus carries no class for agent failure; the agents' own failures sit in the run ledger, on a different denominator.

**Verification gaps are the largest class, and 42 of 66 carry a named countermeasure.** The three-class taxonomy splits the corpus into 33 verification gaps, 18 operator-process failures and 15 external-behavior failures. 42 items carry a named countermeasure (13 guard scripts, 22 tests, one workflow and six other files) that now stands against the failure, which is 63.6 percent (public/failure-corpus.json, measured 2026-09-02).

**The seats completed 84.6 percent of 65 runs against a frozen 80.0 percent baseline.** The fixed study population contains 65 runs from 2026-07-21 through 2026-09-01. Of these, 55 completed and 10 failed or were rejected. The rows record 47 discards. The completion rate is 84.6 percent, rounded from 55 divided by 65. The live aggregate includes later runs and the baseline frozen on 2026-08-11.

**The organization kill switch was pulled exactly once, and 45 decisions went to an append-only log.** The kill switch is a file. Its whole history is five commits, with one global halt set and lifted on 2026-08-20 during a domain change. The decision log held 45 entries on 2026-09-02, D-0001 on 2026-07-13 to D-0045 on 2026-09-02, and permits no edits: a correction is a new entry.

**The design law that survived is positive observation.** A control counts as live only when its refusal has been observed, and a monitor that could not look reports NOT OBSERVED rather than clean. The fence fails unless it watches a real denial, a canary watches the fence, and the dead-man switch judges run conclusions rather than the ledger the watched system writes.

## Measured

Preprint published 2026-09-02 on this site. Zenodo deposit landed 2026-09-09, DOI 10.5281/zenodo.22683647.

## Data

Carried here byte for byte from the canonical site, with the SHA-256 of each file. Each description is the file's own, from its `what`, `count` and `license` fields.

- [data/failure-corpus-2026-09-02.json](data/failure-corpus-2026-09-02.json): The failure corpus exactly as the paper read it. Documented failure modes from a production codebase operated by AI agents, each one recorded when it bit, classified, and where a countermeasure was mechanized, linked to the countermeasure that now prevents it. Count: 66. License: CC BY 4.0, attribution required. Source: https://www.orbytlabs.ai/research/agent-leadership-governance/failure-corpus-2026-09-02.json. SHA-256 efbe0e55e43415c514e187c81b1ab44ab36487dba993860bb7c37e290148f070.
- [data/independent-coding-2026-09-13.json](data/independent-coding-2026-09-13.json): The independent blind coding of the same corpus. A second, independent rater classified every item of the frozen study input of the paper 'Governing an Agent Leadership Team' into the dataset's three-class taxonomy, blind to the published class. This file holds the instructions verbatim, the rater's full coding with a reason per item, the agreement with the published coding, Cohen's kappa with its formula, the confusion matrix, and every disagreement. License: CC BY 4.0. Source: https://www.orbytlabs.ai/research/agent-leadership-governance/independent-coding-2026-09-13.json. SHA-256 1aca107bdd71f371ac74895f4444e22befe57380d0482bc2fe45252efa6bc297.
- [data/study-runs-2026-09-15.json](data/study-runs-2026-09-15.json): The fixed study population of seat runs. A fixed set of study runs that reproduces the governance paper's run totals. Count: 65. License: CC BY 4.0. Source: https://www.orbytlabs.ai/research/agent-leadership-governance/study-runs-2026-09-15.json. SHA-256 c41614ac26e5162d9569be200c28b05edb07dc634e8969324f0526c4da2b11c2.

## Builds on

- Agent-Native Dataset Design, https://doi.org/10.5281/zenodo.19754393 (https://www.orbytlabs.ai/research/agent-native-datasets)

## How to cite

Bartak, J. (2026). Governing an Agent Leadership Team: Guardrail, Kill-Switch, and Liveness Patterns from a One-Human Autonomous Organization (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.22683647

```bibtex
@misc{bartak2026governing,
  author    = {Bartak, Justin},
  title     = {Governing an Agent Leadership Team: Guardrail, Kill-Switch,
              and Liveness Patterns from a One-Human Autonomous Organization},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.22683647},
  url       = {https://doi.org/10.5281/zenodo.22683647}
}
```

## License

CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), as the paper's record states. LICENSE holds the full legal code. Reuse it with attribution: cite the paper as above.

Corrections: report an error at https://www.orbytlabs.ai/contact. A corrected record is published as a new version, and its changelog names what changed.

## Changelog

See CHANGELOG.md.

---

Generated from the records the canonical site renders. Files listed in `.orbyt-research-distribution.json` are rewritten on every sync; edit the source, not this copy.
