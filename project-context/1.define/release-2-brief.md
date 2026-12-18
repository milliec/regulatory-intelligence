# Release 2 Brief: Reading Real Regulatory Text

> DRAFT for the operator's review. A one-page summary of what Release 2 must prove, written before any
> SAD change or build work. The MVP brief (`capstone-brief.md`) still describes the MVP and is not
> replaced. The fund stays fictional; only the regulatory text becomes real.

## Vision

The MVP showed the whole flow on mock passages we wrote ourselves: agents extract rules with a quote,
a separate verifier checks them, a specialist approves at three gates, and plain code calculates the
dates. Release 2 asks the question a real compliance team would ask first: **does it still work on the
real text?**

The agents now read the real public documents that the mock passages only cited. They find the
obligations that apply to the same fictional Part II fund, and every rule still carries a quote that
can be found word for word in the official text. Finding the right passages in long documents is done
by **retrieval (RAG)**: the documents are cut into small passages, and only the passages relevant to a
question are given to the model. Retrieval is the means, not the headline. The headline is: real text
in, checkable rules out, the same gates and the same deterministic dates.

## What changes and what stays

| Stays as in the MVP | Changes in Release 2 |
|---|---|
| The fictional fund and its profile | The source text: real public documents instead of mock passages |
| The three gates, one item at a time, nothing preselected | A new step before extraction: split the documents into passages and retrieve the relevant ones |
| Dates calculated by code, never by a model | A new answer key, written by the operator from the real text |
| The add-only audit log and the read-only GP view | The reviewer sees which passage each rule came from, in the official wording |
| Stand-in mode, so tests run with no model and no downloaded documents | The evaluation measures retrieval and extraction separately |

## The documents

Release 2 uses real versions of what the mock text already cites, for the same framework
(Luxembourg UCI Part II). Checked on 2026-12-18; see "Sources" at the end.

| Mock source | Real document | Publisher | Official language | English available? | Reuse terms |
|---|---|---|---|---|---|
| `SRC-UCILAW` | Law of 17 December 2010 on undertakings for collective investment (consolidated) | Official journal (Legilux) | French | Only unofficial translations by law firms | Luxembourg copyright law excludes official acts and their *official* translations. Unofficial translations are someone's work and are not excluded |
| `SRC-CSSF15627` | CSSF Circular 15/627, as amended by Circular 25/871 (monthly reporting) | CSSF | French | No full translation found; a summary only | The CSSF website asks for prior written consent before its content is reproduced or distributed |
| `SRC-RBELAW` | Law of 13 January 2019 establishing a Register of Beneficial Owners | Official journal (Legilux) | French | Not checked yet | As for the 2010 law |
| `SRC-VATLAW` | Law of 12 February 1979 on value added tax | Official journal (Legilux) | French | Not checked yet | As for the 2010 law |

**Dropped (decided 2026-12-18).** Two mock sources have no real counterpart and are not carried into
Release 2: `SRC-CNMV` (a Spanish regulator, in Spanish) and `SRC-PRACT` (a fictional practitioner
guide). This has two consequences. The planted conflict that `SRC-PRACT` gave the verifier, and the
"unsure" Spanish filing that `SRC-CNMV` gave Gate 2, will not appear in a real-text run unless the real
documents produce their own. Both behaviours stay tested by the MVP's mock run, which is kept.

**Storage (decided).** The repository holds only the official links and a small download script. The
documents are downloaded onto the operator's computer into a git-ignored folder, and a fingerprint of
each file is recorded so a run can prove which version it read. This is safe whatever each
publisher's terms say, and it matches the rule that the repository is public.

**Language (decided 2026-12-18).** Every official text is in French, and the only English versions
are unofficial. So **the agents quote the French official text, and the reviewer sees an English
translation beside each quote.** The French quote is what the quote check proves and what the
answer key holds. The English translation is a reading aid only: it is labelled as unofficial,
nothing is checked against it, and no decision rests on it alone. **The translation is made by the
model** (decided 2026-12-18) and labelled "Unofficial translation, made by AI". Published law-firm
translations are not used: they cannot be republished.

## In and out of Release 2

| In | Out |
|---|---|
| The four documents above, for the same fictional fund | Other funds, frameworks or countries |
| Splitting documents into passages, retrieving the relevant ones, quoting the official wording | Change monitoring (MVP Future Work F-09): planned as Release 3 |
| A new answer key for the real text, written by the operator before any model run | Uploading documents through the app |
| Evaluation that scores retrieval and extraction separately | Live web search or fetching documents during a run |
| Showing the reviewer the source passage for each rule | Committing any document text to the repository |
| A supporting check: retrieval against giving the model a whole document | Any other MVP Future Work item |

## Behaviour you could demo

| # | Story | What you would see |
|---|---|---|
| 1 | **Real text in** | The run lists the documents it read, each with its official link, date and fingerprint. |
| 2 | **Rules with real quotes** | Each extracted rule shows a quote found word for word in the official text, and the passage it came from. |
| 3 | **Retrieval can be checked** | For each expected obligation, the evaluation report says whether the right passage was retrieved, so a miss can be blamed on retrieval or on extraction. |
| 4 | **Nothing else changed** | Gates, date rules, audit log and the GP view behave exactly as in the MVP. |

## Release 2 definition of done

A stranger can score each line pass / fail. The target numbers (Y) come from the new answer key, which
is fixed before any model run so the score cannot be tuned to the result.

| # | Check | How to verify |
|---|---|---|
| 1 | The full flow runs from the downloaded real documents to the GP calendar, with no hand-editing | Watch the demo |
| 2 | Retrieval: the right passage is retrieved for Y of Y expected obligations | Evaluation report |
| 3 | Extraction: the expected rows are found, with every quote word for word in the official text | Evaluation report |
| 4 | Every run records which version of each document it read | Run record |
| 5 | No document text is committed; the real-name scan passes | `git status`, scan command in `CLAUDE.md` |
| 6 | All MVP gate, date and audit-log tests still pass without a model and without downloaded documents | Test log |
| 7 | A run stays inside the time and spend limits the architect sets | Evaluation report |

## Open questions

| Question | Options | Needed by |
|---|---|---|
| How many expected obligations should the new answer key hold? | Keep the MVP's 5 + 1 decoy; let the real text decide | Before the answer key |
| Which part of the 2010 law is in scope? | Part II and the general provisions only; the whole law | Architect |
| How is the CSSF circular handled, given the consent clause? | Download for private use only (decided storage); also ask the CSSF for consent | Before any demo outside the operator's computer |
| Does the hosted stand-in demo change? | Stays mock-only; shows a recorded real run | After the build |

## Risks

- **Language.** The answer key and the quote check work in French, while the reviewer reads the
  English beside it. A reviewer could approve a rule on a wrong translation; the page must make clear
  that the French quote is the one that counts.
- **Long documents.** A rule split across two passages may be retrieved only in part. The chunking
  rules need tests of their own.
- **Versions.** Laws and circulars are amended. A run must say which version it read, or the answer
  key will drift silently.
- **Spend.** Longer inputs cost more per call. The architect sets a per-run limit, as in the MVP.
- **Time.** About 5 days, then stop and review. The new answer key is real work for the operator and
  sits on the critical path.

---

## Sources

- Checked 2026-12-18 by web search; not legal advice.
- Law of 17 December 2010: French official text; unofficial English translations published by law
  firms. CSSF FAQ on the law: https://www.cssf.lu/en/Document/faq-concerning-the-luxembourg-law-of-17-december-2010-relating-to-undertakings-for-collective-investment/
- CSSF Circular 15/627 (French, as amended by 25/871): https://www.cssf.lu/wp-content/uploads/cssf15_627.pdf
- CSSF website terms (consent before reproduction): https://www.cssf.lu/en/terms-of-service-and-privacy-policy/
- Legilux open data on data.public.lu (labels show CC BY 4.0 on one page and CC0 on another):
  https://data.public.lu/en/datasets/62c83bfd9794ec8e47b5bc68/
- Law of 18 April 2001 on copyright, article 8 (official acts and their official translations are not
  protected): https://www.wipo.int/wipolex/en/legislation/details/2932

## Assumptions

- "Same framework" means the documents the mock text already cites; no new framework is added.
- The MVP stays runnable on mock text, so tests and the stand-in demo need no downloads.

## Open Questions

- See the table above.

## Audit

- 2026-12-18 · persona `product-mgr` · action `create-brief` (Release 2 scope from the operator's four
  decisions: real text, same framework, about 5 days, links and a download script)
- 2026-12-18 · persona `product-mgr` · action `update` · language decided by the operator: French
  official quotes, English translation beside each as an unofficial reading aid
- 2026-12-18 · persona `product-mgr` · action `update` · operator decisions: the English translation is
  made by the model and labelled; `SRC-CNMV` and `SRC-PRACT` dropped (their verifier-conflict and
  "unsure" behaviours stay tested by the MVP mock run)
