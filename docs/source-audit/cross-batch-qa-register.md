# Cross-Batch QA Register — SSW Warehouse PRO

Status: Desktop/documentation audit based on the completed batch summaries. No source pages were re-read for this register. Findings marked "verify" require direct source/table/image review before final content import.

## 1. Topic overlap and deduplication decisions

| Topic | Batch appearances | QA classification | Required treatment |
|---|---|---|---|
| 5S | 03, 06 | Intentional reinforcement | Keep warehouse housekeeping and occupational-safety applications distinct; share one canonical definition set. |
| PPE / protective clothing | 04, 06 | Intentional reinforcement | Keep receiving/workwear checks separate from hazard-specific PPE selection. |
| Forklift | 02, 06, 07 | Intentional progression | Equipment identification → pedestrian/workplace safety → operator procedure. Do not collapse into one generic lesson. |
| Pallets / stacking | 02, 04, 05, 07 | Intentional progression | Equipment/pallet specifications → receiving/putaway → picking/storage → safe stacking and forklift handling. |
| GHS | 04, 06, 07 | Shared reference plus appendix | Canonical pictogram catalogue; separate label recognition, hazardous-substance handling and appendix descriptions. |
| Warehouse location and stock control | 03, 04, 05 | Intentional progression | Inventory principles → location/label records → operational picking and putaway. |
| Cargo damage / remarks | 03, 04, 05 | Shared operational concept | Standardize damage vocabulary while preserving inspection, receiving and dispatch contexts. |
| Emergency response | 03, 06, 07 | Intentional reinforcement | Keep general warehouse emergency response, worker health incidents and equipment-specific emergency stops separate. |

## 2. Numerical and legal verification queue

These values were recorded in previous batch summaries but must not be treated as universally valid operating or legal limits until the original page/table and current authoritative requirements are checked.

| Item | Recorded source value or claim | Verification requirement |
|---|---|---|
| Forklift qualification | ≥1 tonne skill training; <1 tonne special education | Verify current Japanese law, exact wording and scope. |
| Forklift travel speed | 8 km/h example | Keep as an example only; actual site speed control takes precedence. |
| Fork height while travelling | 15–20 cm | Preserve source context; verify against original illustration and safe operating guidance. |
| Pallet pickup sequence | 5–10 cm initial lift; 10–20 cm draw-back; 5–10 cm travel clearance | Recheck original page/diagram and ensure no unsafe generalization. |
| Empty pallet stacking | Not 30 or more tiers | Verify original diagram/table and site-specific safe-stacking rules. |
| Cage trolley | Less than 300 kg one-person limit in source summary | Verify exact scope and never reinterpret as a manual-lifting allowance. |
| Walkway clearance | 80 cm and 1.8 m values in prior summary | Verify source context and current applicable regulations. |
| Manual handling percentages | 40% / 24% bodyweight thresholds in prior summary | Verify exact context and legal/medical applicability; do not present as universal safe lifting limits. |
| Storage charge periods | Two-period and three-period systems in earlier summary | Recheck exact calculation periods and avoid mixing systems. |
| Warehouse capacity calculation | Formula recorded in earlier summary | Recheck symbols, units and assumptions against original page. |
| Pallet dimensions/load | Several standard sizes and load values recorded in earlier summary | Recheck source table and distinguish standard dimensions from load ratings. |
| Break duration/work hours | Textbook baseline recorded in Batch 05 | Verify current Japanese labour law and applicable exceptions. |

## 3. Terminology normalization controls

Maintain one canonical glossary entry per Japanese term, with separate context-specific meanings where needed. Do not create duplicate vocabulary records solely because a term appears in more than one batch.

Priority collision checks:
- 荷役 (niyaku): cargo handling; distinguish from storage and transport.
- 入庫 / 出庫 (nyūko / shukko): inbound receipt / outbound dispatch; retain process direction.
- 検品 (kenpin): inspection; retain receiving vs dispatch context.
- 荷崩れ (nikuzure): cargo collapse; connect prevention and incident response.
- 保護具 (hogogu): protective equipment; record the hazard/task-specific PPE separately.
- ロケーション管理 (rokēshon kanri): location management; connect fixed/free location and stock accuracy.
- 危険物 / 有害物 (kikenbutsu / yūgaibutsu): dangerous substances / harmful substances; do not treat as interchangeable.
- ラッシング / ショアリング (rasshingu / shoaringu): securing methods; preserve distinction and source diagrams.

## 4. Visual evidence gaps

The source audit summaries identify visual evidence requiring dedicated extraction and mapping:
- Batch 03: stocktaking/warehouse organization and accident/emergency illustrations; inspect OCR-affected pages 45 and 48.
- Batch 04: pallet, barcode/RFID, GHS and cargo-condition diagrams.
- Batch 05: picking, packaging/taping, machinery and care-mark reference images.
- Batch 06: manual-handling illustration, safety signs and original GHS symbols.
- Batch 07: nine GHS pictograms, forklift inspection/operating diagrams, pallet handling, flexible-container lifting, clamp forklift and container/conveyor diagrams.

Do not substitute generic internet illustrations and label them as original textbook images. Record original PDF page, image identifier, lesson mapping, caption and extraction status.

## 5. CBT coverage map

Recommended question families derived from the batch coverage:
1. Warehouse types, storage conditions and equipment identification.
2. Warehouse contracts, storage charges, duty of care and confidentiality.
3. Storage quality, odour management, 5S, inventory and stock discrepancies.
4. Pallets, labels, barcodes/RFID, measurement and receiving inspection.
5. Fixed/free location, picking methods, dispatch verification and leftover cargo.
6. Distribution processing, packing, cutting tools and machinery hazards.
7. Occupational health, heatstroke, manual handling and cage trolley safety.
8. Safety signs, KYT, pointing-and-calling and GHS hazard recognition.
9. Forklift qualification, pre-start inspection and prohibited actions.
10. Forklift travel, pallet pickup, stacking, parking and special cargo.
11. Container loading/unloading and conveyor emergency procedures.

Every question must carry a source-page reference, tested learning objective, correct answer rationale and explanation of why distractors are incorrect. Numerical questions must include units and source context.

## 6. Integration gates

Do not import a topic into the live app solely because a summary exists. Require:
- source evidence and page reference;
- approved Japanese term and accurate English/Sinhala explanation;
- verified numerical values and legal caveats;
- original image mapping where the question is image-dependent;
- unique learning-objective ID and duplicate check;
- CBT answer/rationale review;
- simulator scenario validation where applicable.

## 7. Next work items (not yet complete)

- Backfill individual committed reports for Batches 01–06 from their source pages and verify each report.
- Extract and map original PDF illustrations and tables.
- Resolve the numerical/legal verification queue.
- Complete Japanese–Romaji–English–Sinhala glossary QA.
- Build the question-to-source evidence matrix.
- Run simulator scenario QA and integration checks.

This register is a control document, not evidence that these downstream tasks have been completed.
