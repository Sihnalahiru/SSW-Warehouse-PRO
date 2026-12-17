# Source Audit — Batch 02 (Printed pages 16–30)

Status: Printed pages 16–30 inspected directly. This report records source content and audit risks; it does not certify current Japanese legal requirements, manufacturer specifications or workplace operating procedures.

Source: `specified_skilled_worker_textbook_202607(3).pdf`. Printed textbook page numbers are used below; physical PDF pages include a cover offset.

## 1. Page-by-page coverage

| Printed page | Verified scope |
|---|---|
| 16 | Fixed/mobile racks; Nestainer positive/reverse types |
| 17 | Pallet supporters; automated warehouse; surveillance cameras; exit guidance lights; rodent/insect controls |
| 18 | Seismic isolation; equipment summary |
| 19 | Freight elevator; vertical automatic conveyor |
| 20 | Counterbalance and reach forklifts; licence/training warning |
| 21 | Order picker/picking forklift; hand pallet truck |
| 22 | Platform trolley, dolly, six-wheel trolley, cage trolley, garment hanger trolley |
| 23 | Picking cart; AGV, AMR, AGF; conveyor definition |
| 24 | Belt, roller, chain and screw conveyors; sorter; crane introduction |
| 25 | Crane qualification categories and equipment qualification summary |
| 26 | Pallet; palletizer/de-palletizer; vanning/devanning |
| 27 | Packing, strapping and stretch-wrapping machines; packaging terminology |
| 28 | Slinging equipment; handheld terminal and warehouse tasks |
| 29 | Needle detector, industrial vacuum, platform scale, dimensioning/weighing system |
| 30 | Sea container dimensions and reefer container |

## 2. Storage systems and warehouse infrastructure

### Rack and storage types
- 固定ラック (Kotei rakku): fixed rack, anchored/installed in a fixed position.
- 移動ラック (Idō rakku): movable rack; rows can be brought together to use floor space efficiently.
- ネステナー (Nesutenā): stackable/knock-down storage frame. The source distinguishes 正ネス (positive type) and 逆ネス (reverse type); their deck/support geometry and handling constraints differ.
- パレットサポーター (Paretto sapōtā): supplementary supports installed on racks to support pallets, distribute load and reduce fall risk.
- 自動倉庫 (Jidō sōko): automated storage/retrieval system; the source identifies a stacker crane as the mechanism moving goods.

### Other facility systems
- 監視カメラ: surveillance/security camera; source also mentions process monitoring.
- 誘導灯: illuminated exit guidance sign.
- ねずみ返し: rodent-exclusion barrier.
- トラップ: insect trap/control equipment.
- 免震装置: seismic-isolation device.

## 3. Material handling equipment — key distinctions

| Equipment | Source-defined purpose / distinction |
|---|---|
| 貨物用エレベーター | Freight-only elevator; respect posted maximum load and authorized users |
| 垂直自動搬送機 | Automatically transfers cargo between floors; explicitly not for carrying people |
| カウンター式フォークリフト | Counterbalance forklift; seated operation, suited to heavier cargo |
| リーチ式フォークリフト | Reach forklift; standing operation, compact manoeuvring in narrower spaces |
| ピッキングフォークリフト / オーダーピッカー | Operator platform rises to access high storage locations and pick/place goods |
| ハンドリフト | Manually operated pallet truck; forks lift pallet and operator moves it by hand |
| 台車 / ドーリー | General platform trolley / handleless dolly |
| 6輪台車 | Six-wheel trolley with a larger platform and protective rails |
| カゴ台車 | Cage trolley; open side requires safety bar during movement |
| ハンガー台車 | Garment trolley carrying clothes on hangers |
| ピッキングカート | Cart for order picking; may include display and barcode reader |

### AGV / AMR / AGF — preserve the source distinction
- AGV (無人搬送車): follows a predetermined route or installed guide.
- AMR (自律走行搬送ロボット): senses surrounding conditions and navigates autonomously to a destination.
- AGF (自動フォークリフト): forklift-shaped automated vehicle transporting pallets/containers without a human operator.

Do not use AGV and AMR as interchangeable labels. AGF is the forklift-form factor, not simply another name for a generic AMR.

## 4. Conveyors, sorting and lifting

- コンベア / コンベヤー: continuous transport in a direction.
- ベルトコンベア: cargo rides on a belt.
- ローラーコンベア: cargo rolls across rollers.
- チェーンコンベア: chain-driven transport; source notes heavy loads and high-temperature environments.
- スクリューコンベア: rotating helical screw moves powders/granular material through a tube.
- ソーター: automatically sorts goods by destination/type; some systems read barcode labels.
- クレーン / 移動式クレーン: lifts and moves heavy cargo. The textbook states that operator qualification is required and varies by load/capacity.

## 5. Warehouse equipment and operations

- パレット: flat platform supporting cargo.
- パレタイザー: automatically stacks cargo onto pallets.
- デパレタイザー: automatically removes cargo from pallets.
- バンニング: loading cargo into a truck/container.
- デバンニング: unloading cargo from a truck/container.
- 梱包機: packages cargo using bands/materials.
- 結束機: bundles cargo with tape/string/banding.
- ストレッチマシン: wraps cargo with stretch film.
- 包装: wrapping an individual product with paper/bag/material.
- 梱包: preparing/consolidating goods into a package or shipping unit.
- ラッピング: wrapping palletized cargo with stretch film to help prevent collapse.
- 玉掛け: attaching slings/rigging to cargo for crane lifting. Source lists wire rope, chain and fibre rope and warns that training/authorization may be required depending on the work.
- ハンディターミナル: handheld computer used for barcode reading and displaying task information; source lists inspection, picking and stocktaking as uses.
- 検針機: detects needles/metal contamination in products.
- 業務用掃除機: industrial vacuum cleaner.
- 台秤: platform scale for weighing cargo.
- 採寸計量器: automated dimensioning and weighing equipment.

## 6. Container facts transcribed from printed page 30

The textbook gives these approximate dimensions:
- Width: about 8 ft (about 2.4 m).
- Standard height: 8 ft 6 in (about 2.6 m).
- High-cube height: 9 ft 6 in (about 2.9 m).
- Length: 20 ft (about 6.1 m) or 40 ft (about 12.2 m).
- Reefer containers have a refrigeration unit and require external electrical power, as described in the source.

These are textbook reference dimensions, not a guarantee of internal clear dimensions or every container model. Keep “nominal/approximate” labels and verify equipment specifications before operational planning.

## 7. High-priority QA findings

1. **Picking forklift qualification table (p.21):** source text includes load-capacity thresholds (1 tonne) and a separate height condition (10 metres). The table layout/OCR may make the conditions appear to overlap. Preserve the original visual table and obtain legal review before turning it into a pass/fail eligibility rule.
2. **Forklift qualification (p.20):** source says qualification/training is required. Exact Japanese legal category depends on vehicle type, rated load and task; do not simplify to one generic certificate.
3. **Crane and slinging (pp.25, 28):** the source's broad qualification summary is not a complete legal decision tree. Verify the specific crane, rated load, slinging task and current statutory training/licence requirements.
4. **Freight elevator (p.19):** “no operator qualification required” in the textbook must not be generalized to every lift type or site. Keep posted load limit and authorized-user controls prominent.
5. **Vertical automatic conveyor (p.19):** explicit no-person-riding warning is a critical safety rule; make it a high-priority scenario.
6. **Cage trolley (p.22):** secure the open side with its safety bar before moving; connect this equipment to the separate safe-use guidance in Part 3.
7. **AGV/AMR/AGF (p.23):** retain three separate definitions and use distinct simulator visuals.
8. **Conveyor types (p.24):** do not conflate roller, chain and screw conveyor mechanisms.
9. **Needle detector (p.29):** distinguish contamination detection from ordinary weighing/dimensioning.
10. **Container dimensions (p.30):** source values are approximate external/nominal descriptions; do not use them as internal loading clearances without checking a specific container.
11. **Images:** equipment diagrams/photos on pp.16–30 need original-PDF image extraction and image-to-term mapping. This text audit does not claim those assets are mapped.

## 8. CBT and simulator scenario candidates

- Choose the correct rack system for a stated space/layout constraint.
- Identify positive vs reverse Nestainer and pallet-support function.
- Freight elevator maximum-load and authorized-user decision.
- Identify “never carry a person” hazard on a vertical automatic conveyor.
- Distinguish counterbalance vs reach forklift from operator position and work environment.
- Order picker vs ordinary forklift: elevated operator platform.
- AGV vs AMR vs AGF route/navigation/form-factor identification.
- Match belt/roller/chain/screw conveyor to its operating mechanism.
- Sorter function and barcode-based destination sorting.
- Palletizer vs depalletizer; vanning vs devanning.
- Select the correct packaging/strapping/stretch-wrapping machine.
- Slings and rigging: stop and refer to authorized trained personnel.
- Handheld terminal tasks: inspection, picking, stocktaking.
- Needle detector purpose and product-contamination risk.
- Reefer container power/refrigeration dependency.

## 9. Audit boundary

Printed pages 16–30 have been inspected and summarized. Legal verification, visual extraction, Japanese-to-English/Sinhala translation QA, glossary normalization, CBT validation and simulator/app integration remain separate gates.
