# SSW Warehouse PRO — Master Source Audit Index

## Audit identity
- Source PDF: `specified_skilled_worker_textbook_202607(3).pdf`
- Physical PDF pages: 123 (cover/page offset applies)
- Printed textbook pages: 1–122
- First-pass source inspection: complete for printed pages 1–122
- Current audit stage: cross-batch QA and repository documentation
- Important: source inspection completion does not mean translation QA, image mapping, regulatory validation, CBT validation, simulator validation, database import or deployment is complete.

## Batch register

| Batch | Printed pages | Main subject coverage | Repository status |
|---|---:|---|---|
| 01 | 1–15 | Textbook structure, warehouse types and temperature classifications, facilities/equipment | Summary exists in prior audit work; repository backfill pending |
| 02 | 16–30 | Warehouse equipment, handling machinery, conveyors, containers and related equipment | Summary exists in prior audit work; repository backfill pending |
| 03 | 31–50 | Transport, warehouse contracts/charges, duties, storage quality, 5S, stocktaking, security and emergencies | Summary exists in prior audit work; repository backfill pending |
| 04 | 51–70 | Pallets, PPE, documents, labels, barcodes/RFID/GHS, measurements, receiving and putaway | Summary exists in prior audit work; repository backfill pending |
| 05 | 71–90 | Location management, picking, dispatch, distribution processing, packing, work planning and Part 3 introduction | Summary exists in prior audit work; repository backfill pending |
| 06 | 91–110 | Occupational safety, health, manual handling, cage trolley, signs, KYT, 5S, hazardous substances and GHS introduction | Summary exists in prior audit work; repository backfill pending |
| 07 | 111–122 | GHS pictograms, forklift standards, driving, loading/unloading, stacking, parking, special cargo and containers | Committed: `batch-07-pages-111-122.md` |

## Audit stage definitions

1. **Source inspection:** page content inspected and summarized.
2. **Source transcription:** original tables, values and labels captured exactly.
3. **Language QA:** Japanese, Romaji, English and Sinhala alignment checked.
4. **Visual QA:** original diagrams, photographs, safety signs and GHS pictograms extracted and mapped.
5. **Regulatory QA:** safety/legal statements checked against current authoritative requirements and jurisdiction.
6. **CBT QA:** question coverage, answer key, distractors and page evidence verified.
7. **Simulator QA:** scenarios, controls, hazards and pass/fail criteria tested.
8. **Integration QA:** approved content imported into the isolated SSW Warehouse PRO repository/app and tested.

## Cross-batch overlap policy

Repeated subjects across different pages are not automatically duplicate records. They must be classified as:
- **Intentional reinforcement:** a topic reappears in a new operational context.
- **Shared reference:** one definition is reused by multiple lessons.
- **Potential duplicate:** same learning objective and same evidence repeated without a distinct purpose.
- **Conflict requiring resolution:** different values or instructions appear for apparently the same condition.

Examples requiring controlled linking rather than deletion:
- 5S appears in storage/workplace organization and occupational safety contexts.
- PPE appears in receiving/work clothing and occupational safety contexts.
- Forklifts and pallets appear in equipment overview, safety rules and operating procedures.
- GHS appears in the hazardous-substances section and its pictogram appendix.

## Current repository record

- Batch 07 report is committed on `main`.
- Batches 01–06 are not yet represented by individual committed audit files.
- Do not claim the complete audit archive is committed until those reports are backfilled and checked.
- Do not modify the app shell or deployment configuration as part of documentation-only audit work.
