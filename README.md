# Smart Prescription & Disease Risk Predictor

## Member 3 — Drug Interaction Detection

The DDI module resolves generic medicine names and compares up to 20 confirmed medicines (190 unique pairs) against the approved DDInter snapshot. It returns known recorded severity, explicit unresolved inputs and database-specific absent-record wording. Checks are stateless; no patient interaction history is stored. Brand names and fuzzy suggestions are never silently converted or accepted.

Start with the [single team handoff](docs/ddi/12-handoff.md), [API contract](docs/ddi/09-api.md), [frontend guide](docs/ddi/10-frontend.md) and [final quality report](docs/ddi/13-quality-report.md). The router/page are tested in the local harness; Member 1 must mount them in the shared application. Member 2's saved-record model is absent, so saved-medicine/dashboard integration is [contract only](docs/ddi/11-integration-contract.md).

The [Task 9 close-out](docs/ddi/14-closeout.md) contains the test synchronization fix, repeated-suite measurements, production-only dependency audit, branch-history secret review and browser coverage limits. NFR-02 and NFR-07 remain Partly; this module is not being declared deployment-ready by passing tests alone.

### Setup and dataset

Run `npm ci` in backend/ and frontend/. Supply MONGODB_URI and the existing authentication environment privately; use backend/.env.example only as a placeholder reference. Never commit real credentials. Download the eight official DDInter CSVs as described in [license notes](docs/ddi/02-license-notes.md) and keep them unchanged in data/raw/ddinter/ (gitignored).

From backend/, run `npm run ddi:import -- --dry-run` first. Then follow the handoff's explicit live database-name confirmation procedure before `npm run ddi:import` and `npm run ddi:verify`. No shared import has been performed by Task 8. Expected counts: **1,939 medicines, 160,235 pairs**; major 26,914, moderate 96,675, minor 6,833, unknown 29,813. The importer pins the inspected source hash; a newer download needs a separate review. Local tests use TEST_MONGODB_URI only. See the handoff for full backend/frontend tests, builds and the isolated preview commands.

### API summary

All routes require Member 1's Bearer authentication, under /api/interactions after mounting:

| Method/path | Purpose |
| --- | --- |
| GET /medicines/search?q=&limit= | Generic autocomplete; q length 2–100, limit 1–20, default 10 |
| POST /resolve | `{ names: string[] }`; exact matches, suggestions or not_found |
| POST /check | Either `{ medicineIds: string[] }` or `{ names: string[] }`; never both; at most 20 items |
| GET /meta | DDInter source, version, citation and disclaimer |

Medicine IDs are opaque DDInter strings, not ObjectIds. Names are limited to 100 characters after trimming. Fewer than two checkable medicines returns checked:false; unresolved names are explicit. See the full contract for response/error shapes. No saved-record or alerts-history endpoint exists.

### DDInter attribution and citation

DDInter 2.0, © Computational Biology & Drug Design Group. [Original data](https://ddinter2.scbdd.com/download/) under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Raw CSVs unchanged. Counts, normalized names and reference fixtures derived for Smart Prescription & Disease Risk Predictor under the same license. [Source disclaimer](https://ddinter2.scbdd.com/terms/) applies. The authors do not guarantee completeness or accuracy and disclaim liability. The project is for non-commercial academic use; consult [02-license-notes.md](docs/ddi/02-license-notes.md) before expanding scope.

> Tian Y, et al. DDInter 2.0: an enhanced drug interaction resource with expanded data coverage, new interaction types, and improved user interface. Nucleic Acids Research. 2025, 53(D1), D1356–D1362. https://doi.org/10.1093/nar/gkae726

This is the project's citation copied from the license notes; those notes explain that the source does not mandate one exact citation sentence.

### Honest limitations

- Generic catalog names only; no brand names or synonyms. Salts, combinations and formulations are not split/merged by guessing.
- Severity-only data; no descriptions, mechanisms or individualized recommendations. The UI explicitly says descriptions are unavailable.
- Pairwise only: no multi-drug, dose, allergy, disease, pregnancy or patient-specific clinical assessment.
- Unknown severity is **recorded, severity not classified**: 29,813 pairs, **18.61%** of recorded pairs. It is not minor or safe.
- Missing entries mean **no interaction found in this database**, never proof of safety. Coverage and accuracy depend on the source snapshot.
- This is not medical advice. Consult a doctor or pharmacist and never stop a medicine without professional advice. The module does not diagnose, prescribe or modify a doctor's prescription.
- Dependency findings, cross-browser testing gaps and pending application/records integration are listed in the final quality report. Passing unit tests does not remove those limitations.
