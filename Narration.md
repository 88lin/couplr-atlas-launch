# COUPLrMap Atlas — Launch Narration

**Event:** COUPLrMap Atlas product launch · OCIAML3 edition
**Runtime:** ~12 minutes spoken, plus live interaction pauses
**Companion artifact:** `index.html` (this folder). Scroll the page top to bottom; the script follows the page exactly.
**Live product:** <https://jing1312.github.io/aml3-pathway-explorer/> (redesign: studio-light workbench, kDa gel-slice bands, theoretical masses, Cys Interactome).
**Presenter controls** · Use `←` and `→` to move between sections when focus is on the page. The network offers two views, link filtering, protein search, zoom and PNG export. The DepMap tabs switch between archived captures and link to the corresponding live tabs.

The first paint shows the final statistics. See Appendix A for the source of each figure.

---

## 00 · Cold open — the hero

**[ON SCREEN]** Hero. Six mapped COP9 proteins appear on the right, with fourteen observed protein pairs.

Good morning.

**COUPLrMap Atlas** brings together **7,021 proteins** from OCIAML3 DIA proteomics, comparing **DW38 with a DMSO control**. The higher pooled-FC group yielded **267 enriched Reactome pathways** at FDR below 0.05. Beside the experiment is a human reference network of **1,072 cysteine site pairs** from published cross-linking mass spectrometry.

The graph shows six mapped COP9 subunits and the **72 observed site pairs** among them.

**[ACTION]** None. Let the hero breathe for three seconds, then press `→`.

---

## 01 · The Atlas — what it sees

**[ON SCREEN]** Section 01. The two metric cards, the pooled direction split and the histogram of all 7,021 pooled fold changes.

**Ratio/Equal FC** gives the pooled DW38-to-DMSO abundance ratio across the whole gel. The minimum-imputed workbook supplies values for all 7,021 protein records. Molecular-weight fraction information comes from the separate per-fraction workbook.

**Individual Max FC** reports the maximum FC in that workbook and the experimental gel slice where it occurs. This readout is available for **5,613** proteins. It answers a question about one slice, while Ratio/Equal FC describes the whole-gel comparison.

The pooled FC is above 1 for **5,359 proteins** and below 1 for **1,662**. The workbench's online analysis on 2026-12-06 used Reactome release 98. At FDR below 0.05, the higher pooled-FC group yielded **267** enriched pathways and the lower group yielded **175**, with **396 unique pathways** across the two groups.

**[ACTION]** Hover the histogram. Point out the shape.

Many pooled ratios are near 1×, which is zero on the log₂ axis. The amber marker identifies GPS1 at **0.92×**.

---

## 02 · GPS1 in two data views

**[ON SCREEN]** Section 02. Two fold-change cards: 0.92 calm cyan, 70.39 hot magenta, fraction chip ">250". Identity strip: Q13098, CSN1/COPS1, COP9 signalosome subunit 1, 17q25.3.

Here is the protein the histogram marked: **GPS1**. UniProt **Q13098**. Also known as **CSN1** or **COPS1** — subunit one of the COP9 signalosome.

The pooled FC is **0.92×**, close to 1×. Its Individual Max FC is **70.39×** in the experimental slice above **250 kDa**.

**[ACTION]** Point to the theoretical mass and experimental fraction cards.

The theoretical mass of **55.54 kDa** comes from the canonical UniProt sequence. The experimental fraction identifies the slice where GPS1 reaches its maximum reported FC. That high-mass slice **may suggest complex membership or other migration behaviour**. Establishing a complex state in this experiment would require additional evidence.

In the published Cys reference, GPS1 is cross-linked to **COPS2, COPS5, COPS3, COPS4 and COPS6**, with 18, 11, 9, 7 and 3 site connections respectively. These five proteins are among the annotated subunits of the COP9 signalosome.

---

## 03 · The COP9 reference subgraph

**[ON SCREEN]** Section 03. The interactive hexagon: six labelled subunits, edge thickness = site-connection count, count badges on every bond, one dashed edge labelled 0.

The diagram arranges six mapped COP9 subunits in a hexagon for comparison. Solid line widths reflect the number of observed cysteine site pairs between the proteins.

**[ACTION]** Hover the GPS1–COPS2 bond. Readout shows 18.

GPS1 to COPS2: **eighteen** site connections. GPS1 to COPS5: eleven. To COPS3: nine. To COPS4: seven. To COPS6: three.

**[ACTION]** Hover the dashed edge between COPS3 and COPS4.

And one dashed edge: **COPS3 to COPS4 — zero**. Of the fifteen possible pairs among six subunits, **fourteen are cross-linked**. Only this one pair has no observed cross-link in the reference.

**[ACTION]** Click GPS1 to pin it; the readout lists its five partners and 48 internal connections. Then click again to unpin.

The full mapped reference has **72 site connections among these six subunits** and **zero observed edges from these six to other mapped proteins**. The annotated COP9 signalosome includes additional subunits.

The counts use **1,072 mapped site connections** with endpoints matched by exact human UniProt accession. Ten records with unresolved COPS7A-or-COPS7B endpoints were omitted from the network edges. Other interactions can be documented by different studies and evidence types.

**[ACTION]** Switch to **Full Cys network**. Find GPS1 by gene or accession and zoom to the selected node.

The reference network contains **419 proteins** and **739 protein pairs**. RPL9 has 50 observed partners. The dashed ring marks the six mapped COP9 subunits in the full view.

**[ACTION]** Set **Min. links** to 5. The graph and its displayed counts update. Switch **Bonds** to **By chemistry** to see BMSO in amber and DBrASO in cyan.

One provenance note before we move on: seventy-one of the seventy-two internal connections come from **PXD014673**, the BMSO chemistry study. One COPS4–COPS6 connection comes from **PXD037443**, the DBrASO study. The page labels every bond with its source.

**[ACTION]** Press **Export PNG** to save the whole selected network with the active threshold, displayed counts and source IDs. Then press **Reset** to return to Complex view.

Below the panel, the workbench capture shows GPS1 and its immediate cross-link neighbourhood. Solid lines connect GPS1 to its partners, and dashed lines show the nine links among those partners. **376 of the 419 mapped reference proteins** have pooled FC records in the OCIAML3 dataset.

**[ACTION]** Press `→`.

---

## 04 · Cross-links — evidence at residue resolution

**[ON SCREEN]** Section 04. Partner list at left; site-pair table at right; "GPS1 cysteines engaged" chips; the reference-evidence notice.

What is a cross-link record, precisely? Two cysteine residues — one from each protein — joined by a cross-linker and read out by mass spectrometry. It is physical proximity pinned to exact sequence positions.

**[ACTION]** Click **COPS2** in the partner list.

GPS1 and COPS2 have eighteen site pairs in the reference. These include GPS1 C175 to COPS2 C240, C175 to C276, and C184 to C179. Seven distinct GPS1 cysteines are represented. The panel also shows COPS2's pooled Ratio/Equal FC in OCIAML3.

**[ACTION]** Click **COPS5**, then **COPS6**. Let the table change each time.

Every row carries its chemistry and its study. All forty-eight GPS1 connections come from PXD014673, BMSO chemistry.

The Cys reference supplies residue-level observations from two published human studies. The OCIAML3 experiment supplies the fold-change measurements. BioGRID provides curated gene-level observations, including physical and genetic interactions.

---

## 05 · Two independent lines converge

**[ON SCREEN]** Section 05. Convergence diagram: cross-link partners at left, DepMap RNAi top co-dependencies at right, four gradient curves crossing between them. The 4/5 stat.

DepMap measures something completely different from cross-linking. It perturbs genes across hundreds of cell lines and asks: which genes' fitness profiles track each other? That ranking is called **co-dependency**.

For GPS1, the RNAi top five co-dependencies are: **COPS8 at zero point five one, COPS4 at zero point five zero, COPS6 at zero point four seven, COPS5 at zero point four seven, COPS2 at zero point four six.**

Compare with our cross-link partners: COPS2, COPS5, COPS3, COPS4, COPS6.

**Four of the five cross-link partners appear in DepMap's RNAi top five**: COPS2, COPS4, COPS5 and COPS6. This overlap can help prioritise follow-up studies.

**[ACTION]** Pause. Then point to the amber disclaimer panel and read it deliberately.

DepMap co-dependency is a correlation of gene-effect profiles across cell lines. Cross-linking records physical proximity under the conditions of the source studies. COPS3 appears in the reference cross-link list, and COPS8 appears in the DepMap top five. Each list has its own measurement and coverage.

---

## 06 · DepMap — the dependency landscape

**[ON SCREEN]** Section 06. Left: page capture of the COUPLrMap Atlas GPS1 panel with the DepMap button ringed. Right: browser frame with the real DepMap overview capture and four tabs.

The protein panel keeps both fold changes, the theoretical mass and the experimental fraction in view. It links to human records in **DepMap, BioGRID and UniProt**. In this presentation, each archive tab has a link to the corresponding live DepMap view. The live site can request browser verification.

**[ACTION]** Click through the four tabs: Overview → Perturbation Effects → Characterization → Predictability. Name each as it appears.

The **Overview** identifies GPS1 as G protein pathway suppressor 1, also called CSN1 or COPS1. The saved view reports a dependency in **1,334 of 1,361** lines for CRISPR (26Q3+Score / Chronos) and **590 of 711** lines for RNAi (DEMETER2). Both results carry DepMap's common-essential label.

**Perturbation Effects** shows the gene-effect distributions per lineage. **Characterization** gives expression, copy number, mutation and methylation across cell lines. The saved prediction performance is **percentile 88.5 (r = 0.310)** for CRISPR and **percentile 96.1 (r = 0.438)** for RNAi.

The saved target tractability panel marks a druggable structure as available. It also reports its bioactive-compound, ligand-based assessment and enzyme flags.

Everything you can inspect here — gene information, dependencies, co-dependencies, expression, copy number, mutations — is one click from any protein in the atlas.

---

## 07 · BioGRID — the curated interaction record

**[ON SCREEN]** Section 07. Gateway capture with the BioGRID button ringed; header crop with *Homo sapiens* ringed; the full summary capture; evidence bars; network capture.

The second handoff: **BioGRID**. And notice the word *human*. The link leaves the atlas already restricted to **Homo sapiens, taxon 9606** — the panel footer says so explicitly, alongside the UniProt and PRIDE handoffs.

**[ACTION]** Point to the ringed header crop.

The result page confirms it: GPS1, aliases COPS1 and CSN1, species **Homo sapiens** at the top right of the card. This is not a generic search page and not another organism's record. It is the curated human interaction record for this exact gene.

The summary: **two hundred and sixty-six proteins and genes, one hundred and sixty-one publications, four hundred and seventy-six curated interactions.**

**[ACTION]** Gesture down the evidence bars as you name them.

By evidence class: **Physical high-throughput, 193. Physical low-throughput, 37. Genetic high-throughput, 4. Genetic low-throughput, 3. More than one evidence type, 29.**

And the network view: **266 nodes, 1,873 edges** — 1,803 physical, 8 genetic, 62 both — with GPS1 at the center of its curated neighbourhood. Look at the top of the interactor table: COPS2, COPS3, COPS5, COPS8, COPS4, COPS6. The signalosome again, from a third direction.

BioGRID blocks cross-origin embedding, so these are verified captures of the real pages; the button opens the exact Homo sapiens result page you see here.

Remember the distinction from section four: BioGRID is gene-level curated literature evidence, physical *and* genetic. The Cys layer is residue-level proximity from two studies. Both are valuable. Neither substitutes for the other. The atlas shows both, labelled.

---

## 08 · Sources — where the cross-links come from

**[ON SCREEN]** Section 08. Two paper cards, the four-step pipeline, the CSN7 split bar, the reference-layer notice.

Provenance, because a reference layer is only as good as its sourcing.

**Gutierrez et al., PNAS 2020** used BMSO in **PXD014673**. The Cys reference selection includes 81 records from this deposit, 71 of which have resolved endpoints.

**Jiao et al., Analytical Chemistry 2023** used DBrASO in **PXD037443**. The reference includes **1,001** mapped records from this deposit.

The pipeline is four steps. Source datasets. Extraction of cysteine–cysteine pairs with their chemistry. Protein mapping by **exact human UniProt accession** — no isoform merging, no gene-level merging; the CSN1 through CSN6 labels are resolved with the accession table shipped with the data. Then aggregation: **seventy-one plus one thousand and one equals one thousand and seventy-two site connections, seven hundred and thirty-nine pairs, four hundred and nineteen proteins.**

**[ACTION]** Point to the CSN7 bar: 71 solid, 10 hatched.

Ten selected PXD014673 records carry an unresolved **COPS7A-or-COPS7B** label. The network includes only edges with resolved endpoints. The paper, PubMed and PRIDE links on each card lead to the study and its deposit.

---

## 09 · Close — the workbench is online

**[ON SCREEN]** Closing section. "The workbench is online." Provenance summary. Four buttons.

This presentation and the workbench are accessible online. The workbench brings together OCIAML3 DW38/DMSO DIA measurements, Reactome enrichment, theoretical masses derived from UniProtKB sequences, human XL-MS reference records, and context from DepMap and BioGRID.

Open GPS1 to see its two fold-change readouts, its experimental fraction and its links to external resources.

Thank you.

**[ACTION]** Click **Open COUPLrMap Atlas**. Leave the live site on screen for questions.

---

## Appendix A · Numbers cheat sheet (verified)

| Claim | Value | Source |
|---|---|---|
| Reactome enrichment | At FDR < 0.05, 267 for pooled FC > 1 and 175 for pooled FC < 1, 396 unique pathways across both | workbench online analysis, release 98, 2026-12-06 |
| Proteins in atlas | 7,021 | proteins.json |
| Higher / Lower (Ratio/Equal) | 5,359 / 1,662 | proteins.json |
| Proteins with Individual Max FC and fraction | 5,613 available, 1,408 missing | proteins.json |
| GPS1 Ratio/Equal FC | 0.92 (0.9213) | proteins.json |
| GPS1 individual max FC / band | 70.39 (70.386) / >250 kDa gel slice | proteins.json + live panel |
| GPS1 theoretical mass | 55.54 kDa · UniProtKB 2026_04 canonical, sequence v4 | protein-molecular-weights.json + live panel |
| Treatment | DW38 vs DMSO | live workbench header |
| Reference overlap with OCIAML3 | 376 of 419 proteins quantified | computed intersection + live interactome footer |
| Partner pooled FCs | COPS2 1.27 · COPS5 1.16 · COPS3 0.84 · COPS4 1.16 · COPS6 2.58 | proteins.json + live panel |
| GPS1 cross-link partners | COPS2 18, COPS5 11, COPS3 9, COPS4 7, COPS6 3 = 48 | cys-interactions.json |
| Six mapped COP9 subunits | 72 site pairs among the six, 14 of 15 protein pairs, zero observed edges to other mapped proteins | cys-interactions.json |
| COP9 chemistry split | 71 BMSO (PXD014673) + 1 DBrASO (PXD037443, COPS4–COPS6) | cys-interactions.json |
| Network size | 419 proteins · 739 pairs · 1,072 connections | cys-interactions.json |
| Cys reference selection | PXD014673: 71 mapped + 10 ambiguous; PXD037443: 1,001 mapped | Cys reference and source studies |
| Hubs (unique partners) | RPL9 50, GAPDH 43, RPL23 42, RPL3 40, RPS16 37 | cys-interactions.json |
| DepMap RNAi top co-deps | COPS8 .51, COPS4 .50, COPS6 .47, COPS5 .47, COPS2 .46 | depmap-real capture |
| DepMap CRISPR top co-deps | SRD5A2 .38, COPS8 .37, COPS6 .33, EMG1 .32, PRB3 .29 | depmap-real capture |
| DepMap dependency | CRISPR (26Q3+Score / Chronos) 1,334/1,361 and RNAi (DEMETER2) 590/711, both common essential | saved DepMap Overview |
| DepMap prediction performance | CRISPR percentile 88.5 (r = 0.310) and RNAi percentile 96.1 (r = 0.438) | saved DepMap Overview |
| DepMap tractability | Bioactive No · Druggable structure Yes · Ligand-based No · Enzyme No | depmap-real capture |
| GPS1 identity | 17q25.3 · ENSG00000169727 · Entrez 2873 · CSN1/COPS1 | depmap-real capture |
| BioGRID summary | 266 proteins/genes · 161 publications · 476 interactions | biogrid capture |
| BioGRID evidence classes | Phys HTP 193 · Phys LTP 37 · Gen HTP 4 · Gen LTP 3 · >1 type 29 | biogrid capture |
| BioGRID network | 266 nodes · 1,873 edges (1,803 phys / 8 gen / 62 both) | biogrid network capture |

## Appendix B · Anticipated questions

**"Is the cross-link data measured in OCIAML3?"**
No. It is a literature-derived human reference layer from two published XL-MS studies (PXD014673, PXD037443). It is displayed beside, and labelled separately from, the OCIAML3 DIA measurements.

**"Does the DepMap overlap prove the complex?"**
No. Co-dependency is correlation of fitness profiles across cell lines, not binding. The overlap (4 of 5) is independent corroborating interest, not proof. The cross-links are the physical evidence; DepMap is functional context.

**"Why is COPS3–COPS4 dashed?"**
No cross-link observed for that pair in the reference. Absence of an observed cross-link is not proof of absence of contact — it is simply unobserved, and drawn as such.

**"Why are 10 records excluded from the network?"**
Their endpoint label is unresolved between COPS7A and COPS7B. The mapped network includes edges with resolved UniProt accessions.

**"Why screenshots instead of live embeds for DepMap/BioGRID?"**
BioGRID sends X-Frame-Options (cross-origin framing blocked). DepMap requires a verified browser session that cannot be carried in a third-party frame. Both are shown as verified 2× page captures with full-resolution originals and direct links to the exact live pages.

**"What does the >250 kDa fraction mean?"**
It is the experimental gel slice where GPS1 has its maximum reported FC. The theoretical canonical-sequence mass is 55.54 kDa. A high-mass fraction may suggest complex membership or other migration behaviour. Establishing a complex state in the OCIAML3 experiment would require additional evidence.

**"Is the theoretical mass measured?"**
No — it is computed from the canonical UniProt sequence (UniProtKB 2026_04, sequence v4), average unmodified mass. The panel labels it as theoretical, distinct from the experimental gel band.

**"One cell line only?"**
Yes — this edition ships OCIAML3 DIA proteomics. The atlas's structure (measurements + labelled reference layers + outbound evidence) is what carries to future datasets.

## Appendix C · Capture provenance & live links

- Product captures (redesign, verified 2026-12-06): `assets/full/redesign-panel.png`, `assets/full/redesign-interactome.png`. Live product: <https://jing1312.github.io/aml3-pathway-explorer/>
- DepMap captures in `assets/full/depmap-*.png` (3840×2160), verified 2026-12-05. [Live DepMap GPS1 overview](https://depmap.org/portal/gene/GPS1?tab=overview)
- BioGRID captures: `assets/full/biogrid-summary.png`, `assets/full/biogrid-network.png`. Live: <https://thebiogrid.org/109131/summary/homo-sapiens/gps1.html>
- Product panel captures: superseded by the redesign captures above (studio-light panel with theoretical MW, kDa band spectrum and DepMap/BioGRID/UniProt handoffs).
- Gutierrez et al. [DOI](https://doi.org/10.1073/pnas.1915542117) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/32034103/) · [PRIDE PXD014673](https://www.ebi.ac.uk/pride/archive/projects/PXD014673)
- Jiao et al. [DOI](https://doi.org/10.1021/acs.analchem.2c04986) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/36652389/) · [PRIDE PXD037443](https://www.ebi.ac.uk/pride/archive/projects/PXD037443)
- Data generated: 2026-12-03 · cell OCIAML3 · assay DIA proteomics · FC metric Ratio/Equal normalized (min-imputed workbook).
