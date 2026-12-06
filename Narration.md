# COUPLrMap Atlas — Launch Narration

**Event:** COUPLrMap Atlas product launch · OCIAML3 edition
**Runtime:** ~12 minutes spoken, plus live interaction pauses
**Companion artifact:** `index.html` (this folder). Scroll the page top to bottom; the script follows the page exactly.
**Live product:** <https://jing1312.github.io/aml3-pathway-explorer/> (redesign: studio-light workbench, kDa gel-slice bands, theoretical masses, Cys Interactome).
**Presenter controls:** `←` / `→` jump between sections. Every interactive panel mentioned below is live on the page — the cues marked **[ACTION]** are things you actually do on stage. The signalosome panel carries a full instrument strip (view, labels, pulses, bond colour, five sliders, export, reset); feel free to play with it live.

> Delivery note: the page is dark and cinematic; give each reveal a beat before speaking over it. All figures spoken here are verified against the source data (`data/proteins.json`, `data/cys-interactions.json`), the UniProt mass table, or the verified page captures. Statistics render at their final values from first paint (the entrance is a focus settle, not a numeric count-up), so no intermediate figure can be misread as a different dataset. Do not round numbers up in speech — say them as written.

---

## 00 · Cold open — the hero

**[ON SCREEN]** Hero. The COP9 signalosome renders live at right: six glowing subunits, fourteen weighted bonds, pulses travelling along each bond. A faint mass-spectrum baseline runs under it.

Good morning.

Every proteomics dataset answers the question we asked it. If we ask *"how much of each protein is there?"*, we get a table of abundances — and we stop there.

Today we're launching a tool that asks a second question of the same data: *"what is each protein touching?"*

This is **COUPLrMap Atlas**. One cell line — **OCIAML3**, a human acute myeloid leukemia line, treated with **DW38 against a DMSO control** — read as a network of evidence. **Seven thousand and twenty-one proteins** measured by DIA proteomics. **Two hundred and sixty-seven Reactome pathways.** And beside the measurements, a reference layer of **one thousand and seventy-two cysteine cross-link site connections** drawn from published human cross-linking mass spectrometry.

The structure you see rendering on the right is not decoration. It is six proteins and seventy-two real cross-linked site connections from the data. By the end of this talk you will know why it is the cleanest thing in the entire network — and why that matters.

**[ACTION]** None. Let the hero breathe for three seconds, then press `→`.

---

## 01 · The Atlas — what it sees

**[ON SCREEN]** Section 01. Two metric cards, the direction split bar animates to 5,359 / 1,662, and the histogram of all 7,021 fold changes draws in.

The atlas keeps two measurements side by side for every protein, and the distinction is the whole design.

The first is **Ratio/Equal fold change** — the pooled abundance fold change of **DW38 against DMSO**, aggregated across the whole gel, from the min-imputed workbook. It tells you the direction and magnitude of the overall change. It does **not** tell you the molecular-weight fraction in which the protein runs.

The second is **individual max fold change** — the largest change observed in any single experimental gel slice, reported with that slice's kDa band. It comes from a **separate per-fraction data view**. The two readings are complementary and not interchangeable: the pooled ratio cannot stand in for the per-fraction maximum, and the maximum cannot stand in for the pooled ratio.

Across the dataset, **five thousand three hundred and fifty-nine proteins** move higher and **one thousand six hundred and sixty-two** move lower on the pooled metric. **Five thousand six hundred and thirteen** proteins also carry an individual-max measurement. The **two hundred and sixty-seven Reactome pathways** quoted throughout come from the workbench's **online Reactome enrichment analysis at FDR below 0.05** — not from a static pathway list.

**[ACTION]** Hover the histogram. Point out the shape.

Look at the distribution. Most of the proteome sits near zero — unchanged. The tails are where biology lives. And notice the amber marker: a protein at **0.92**, essentially dead center. Unremarkable. Keep it in mind; we're coming back to it in ninety seconds.

---

## 02 · GPS1 — the protein that looks unchanged

**[ON SCREEN]** Section 02. Two fold-change cards: 0.92 calm cyan, 70.39 hot magenta, fraction chip ">250". Identity strip: Q13098, CSN1/COPS1, COP9 signalosome subunit 1, 17q25.3.

Here is the protein the histogram marked: **GPS1**. UniProt **Q13098**. Also known as **CSN1** or **COPS1** — subunit one of the COP9 signalosome.

Pooled across the gel, its fold change is **zero point nine two**. On any abundance-ranked list, GPS1 is invisible.

But its individual max fold change is **seventy point three nine** — a seventy-fold spike in a single gel slice, the slice above **two hundred and fifty kDa**.

Same protein. Same experiment. Two measurements, two completely different stories. A pipeline that keeps only the pooled number deletes this protein from consideration. The atlas keeps both, so the spike stays visible.

**[ACTION]** Point to the mass-paradox panel: 55.54 kDa on the left, >250 kDa on the right.

And now a detail worth separating carefully. The panel computes GPS1's **theoretical mass from its canonical UniProt sequence: fifty-five point five four kDa**. Its strongest experimental change, however, runs in the gel slice **above two hundred and fifty kDa**. These are different quantities — a computed sequence mass and an observed migration band. A peak that far above the canonical mass **may suggest complex membership or other migration behaviour** in the gel; the fraction by itself does not establish a complex state. The cross-link reference on the next slide supplies separate physical evidence.

Pooled abundance alone would leave GPS1 unremarkable. The cross-link reference adds a second view of the same protein: which proteins it physically contacts.

The cross-link reference answers with five partners: **COPS2, COPS5, COPS3, COPS4 and COPS6** — eighteen, eleven, nine, seven and three site connections respectively. **Forty-eight** in total. And notice their own pooled fold changes in the panel: 1.27, 1.16, 0.84, 1.16, 2.58 — quiet proteins, every one of them. Abundance would never have grouped these six together.

If those names look familiar, they should. They are the rest of the COP9 signalosome.

---

## 03 · The signalosome — a closed complex

**[ON SCREEN]** Section 03. The interactive hexagon: six labelled subunits, edge thickness = site-connection count, count badges on every bond, one dashed edge labelled 0.

This is the structure from the opening slide, now interactive. Six subunits. Every bond you see is a set of observed cysteine–cysteine cross-links; the thickness is the number of distinct site connections for that pair.

**[ACTION]** Hover the GPS1–COPS2 bond. Readout shows 18.

GPS1 to COPS2: **eighteen** site connections. GPS1 to COPS5: eleven. To COPS3: nine. To COPS4: seven. To COPS6: three.

**[ACTION]** Hover the dashed edge between COPS3 and COPS4.

And one dashed edge: **COPS3 to COPS4 — zero**. Of the fifteen possible pairs among six subunits, **fourteen are cross-linked**. Only this one pair has no observed cross-link in the reference.

**[ACTION]** Click GPS1 to pin it; the readout lists its five partners and 48 internal connections. Then click again to unpin.

Now the number that makes this read as a *complex* within the reference: **seventy-two site connections inside the hexagon — and no observed cross-links from any of these six proteins to proteins outside the complex, in the current Cys reference subgraph.** Four hundred and nineteen proteins in that subgraph, and the signalosome's edges stay within its six subunits.

Let me state the scope precisely, because it matters: these counts describe the **displayed Cys subgraph** — one thousand and seventy-two mapped site connections, endpoints matched by exact human UniProt accession, with the ten ambiguous COPS7A-or-COPS7B records excluded from edges. **An absence of observed cross-links is not evidence of an absence of interactions.** BioGRID and DepMap record further physical and functional evidence for these proteins, and the workbench shows those layers separately.

**[ACTION]** Switch the segmented control to **Full atlas**. Wait for the crossfade.

Here is the whole reference network: four hundred and nineteen proteins, seven hundred and thirty-nine pairs. A dense core — ribosomal proteins and GAPDH dominate it; RPL9 alone has fifty partners — surrounded by a sparse halo. And at right, inside the dashed ring, the signalosome subgraph: no observed Cys edges leave its six subunits.

Cross-linking mass spectrometry sees a stable, closed physical complex. That is exactly what a stable complex should look like. This is the argument for keeping a cross-link layer beside abundance data: it reveals *structure* that fold changes cannot.

**[ACTION]** Drag the **Min. links** slider to 5. Watch thin bonds fade. Try **Bond weight**, **Glow**, **Node size**, **Motion** — every slider redraws live. Switch **Bonds** to *By chemistry*: amber is BMSO, cyan is DBrASO.

One provenance note before we move on: seventy-one of the seventy-two internal connections come from **PXD014673**, the BMSO chemistry study. One COPS4–COPS6 connection comes from **PXD037443**, the DBrASO study. The page labels every bond with its source.

**[ACTION]** Press **Export PNG** if you want this figure for your own slides — it downloads the current state, sliders and colour mode included. Then **Reset**, return to Complex view.

Below the panel, the same complex as the product now draws it: the redesigned **Cys Interactome** opens a radial ego-subnetwork for GPS1 — solid bonds for direct cross-links, dashed lines for the nine inter-partner bridges. And one number worth saying: **three hundred and seventy-six of the four hundred and nineteen reference proteins are also quantified in OCIAML3**. The reference layer overlaps the experiment deeply — while remaining a separate, labelled evidence source.

**[ACTION]** Press `→`.

---

## 04 · Cross-links — evidence at residue resolution

**[ON SCREEN]** Section 04. Partner list at left; site-pair table at right; "GPS1 cysteines engaged" chips; the reference-evidence notice.

What is a cross-link record, precisely? Two cysteine residues — one from each protein — joined by a cross-linker and read out by mass spectrometry. It is physical proximity pinned to exact sequence positions.

**[ACTION]** Click **COPS2** in the partner list.

For GPS1 and COPS2: eighteen records. GPS1 cysteine 175 to COPS2 cysteine 240. Cysteine 175 to 276. Cysteine 184 to 179 — and so on. Seven distinct GPS1 cysteines engage this one partner. Each partner row also carries that partner's own OCIAML3 fold change, so you can see at a glance that the physical neighbourhood is abundance-quiet.

**[ACTION]** Click **COPS5**, then **COPS6**. Let the table change each time.

Every row carries its chemistry and its study. All forty-eight GPS1 connections come from PXD014673, BMSO chemistry.

Now the sentence that must be said plainly, and is printed on the page: **this is reference evidence, not a measurement of our experiment.** These cross-links come from published human studies. They are a reference layer laid beside the OCIAML3 data. They are not measurements of the OCIAML3 experiment itself. The atlas labels them that way everywhere they appear.

And note what this layer is *not*: it is not BioGRID. BioGRID curates gene-level interactions from the literature — physical and genetic. The Cys layer is residue-level physical proximity from two specific studies. Different evidence types. The atlas keeps them separate and labelled, and never merges them into one undifferentiated "interaction" claim.

---

## 05 · Two independent lines converge

**[ON SCREEN]** Section 05. Convergence diagram: cross-link partners at left, DepMap RNAi top co-dependencies at right, four gradient curves crossing between them. The 4/5 stat.

DepMap measures something completely different from cross-linking. It perturbs genes across hundreds of cell lines and asks: which genes' fitness profiles track each other? That ranking is called **co-dependency**.

For GPS1, the RNAi top five co-dependencies are: **COPS8 at zero point five one, COPS4 at zero point five zero, COPS6 at zero point four seven, COPS5 at zero point four seven, COPS2 at zero point four six.**

Compare with our cross-link partners: COPS2, COPS5, COPS3, COPS4, COPS6.

**Four of the five cross-link partners — COPS2, COPS4, COPS5, COPS6 — sit in DepMap's RNAi top five.** Two independent experimental modalities agree on the same neighbourhood. That agreement is hypothesis-generating: it prioritises follow-up, and it does not establish a mechanism.

**[ACTION]** Pause. Then point to the amber disclaimer panel and read it deliberately.

And here is the discipline the workbench enforces, which I want to say out loud: **co-dependency is a correlation of gene-effect profiles across cell lines. It is not physical binding.** Cross-linking measures physical proximity; DepMap measures shared essentiality. The two are independent, and neither proves the other. COPS3 has cross-links but no top-five co-dependency; COPS8 co-depends but has no GPS1 cross-link in the reference. A tool that merged these evidence types into one undifferentiated interaction claim would overstate what was measured. This one keeps them labelled and separate.

---

## 06 · DepMap — the dependency landscape

**[ON SCREEN]** Section 06. Left: page capture of the COUPLrMap Atlas GPS1 panel with the DepMap button ringed. Right: browser frame with the real DepMap overview capture and four tabs.

The atlas does not trap you inside itself. The redesigned protein panel keeps both fold changes, the theoretical mass and the peak gel band in view, and offers **three handoffs — DepMap, BioGRID and UniProt** — each querying Homo sapiens records. One click on **DepMap** hands off to the live resource with the gene symbol. No re-typing, no ambiguity about which gene.

What you land on is the real DepMap page for GPS1. These frames are verified page captures of it — DepMap requires a verified browser session, so it cannot be embedded live here; the button below opens the actual page.

**[ACTION]** Click through the four tabs: Overview → Perturbation Effects → Characterization → Predictability. Name each as it appears.

On the **Overview**: gene identity — G protein pathway suppressor 1, aliases CSN1 and COPS1, locus 17q25.3, Ensembl ENSG00000169727, Entrez 2873. Cell-line dependency: **CRISPR 1334 of 1361 lines, RNAi 590 of 711 — both flagged COMMON ESSENTIAL.** This is a gene most cancer cell lines cannot live without.

**Perturbation Effects** shows the gene-effect distributions per lineage. **Characterization** gives expression, copy number, mutation and methylation across cell lines. **Predictability** shows how well dependency can be predicted from omics features: GPS1 sits at the **88.5th percentile for CRISPR and the 96.1st for RNAi** — highly predictable.

And target tractability: bioactive compounds — no. Druggable structure — **yes**. Ligand-based assessment — no. Enzyme — no. A structurally druggable, common-essential gene with no current chemical matter: exactly the kind of target a dependency landscape is built to surface.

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

Study one: **Gutierrez et al., PNAS 2020** — *Structural dynamics of the human COP9 signalosome revealed by cross-linking mass spectrometry and integrative modeling.* Dataset **PXD014673**, BMSO chemistry. Eighty-one source records; seventy-one mapped.

Study two: **Jiao et al., Analytical Chemistry 2023** — *Exploring an Alternative Cysteine-Reactive Chemistry to Enable Proteome-Wide PPI Analysis by Cross-Linking Mass Spectrometry.* Dataset **PXD037443**, DBrASO chemistry. One thousand and one records; all one thousand and one mapped.

The pipeline is four steps. Source datasets. Extraction of cysteine–cysteine pairs with their chemistry. Protein mapping by **exact human UniProt accession** — no isoform merging, no gene-level merging; the CSN1 through CSN6 labels are resolved with the accession table shipped with the data. Then aggregation: **seventy-one plus one thousand and one equals one thousand and seventy-two site connections, seven hundred and thirty-nine pairs, four hundred and nineteen proteins.**

**[ACTION]** Point to the CSN7 bar: 71 solid, 10 hatched.

And the ten records we did *not* map. Of the eighty-one PXD014673 records, ten carry an unresolved **COPS7A-or-COPS7B** label. We cannot say which paralogue the endpoint is. So those ten stay in the source table — visible, auditable — but they are **not drawn as confirmed network edges**. An ambiguous endpoint is not an edge. Publishing the ambiguity is part of publishing the data.

Say it once more, because it is the contract this tool makes with you: **literature-derived human reference data, not a direct measurement of the OCIAML3 experiment.** The atlas overlays it beside the DIA measurements so physical context is available — without ever letting it be confused with the experiment's own numbers.

---

## 09 · Close — the workbench is online

**[ON SCREEN]** Closing section. "The workbench is online." Provenance summary. Four buttons.

One cell line. Seven thousand and twenty-one proteins. Two hundred and sixty-seven Reactome pathways from online enrichment. Four hundred and nineteen reference-network proteins, seven hundred and thirty-nine cross-linked pairs, one thousand and seventy-two site connections.

To be clear about what is public: this presentation page and the workbench are reachable online. The underlying measurements come from the **OCIAML3 DW38/DMSO DIA experiment**; canonical masses from **UniProtKB**; the cross-link layer from **two published human XL-MS studies**; dependency and interaction context from **DepMap and BioGRID**. Each layer keeps its source labelled, and the reference layers are not measurements of our experiment.

Within those labelled layers, the story holds together: a protein that is unremarkable in pooled abundance shows a strong single-fraction change, sits in a COP9 subgraph that reads as closed in the cross-link reference, and shares four of five partners with an independent functional-dependency ranking. Each step is supported by its own source, and none of them is asked to carry more than it measures.

That is what COUPLrMap Atlas is for: measurements with their evidence attached.

The workbench is online. Open a protein, read both views, and follow the handoffs to the primary sources.

Thank you.

**[ACTION]** Click **Open COUPLrMap Atlas**. Leave the live site on screen for questions.

---

## Appendix A · Numbers cheat sheet (verified)

| Claim | Value | Source |
|---|---|---|
| Reactome pathways | 267 at FDR < 0.05, from online Reactome enrichment in the workbench | live workbench (Reactome analysis) |
| Proteins in atlas | 7,021 | proteins.json |
| Reactome pathways | 267 | product / brief |
| Higher / Lower (Ratio/Equal) | 5,359 / 1,662 | proteins.json |
| Proteins with individual-max FC | 5,613 | proteins.json |
| GPS1 Ratio/Equal FC | 0.92 (0.9213) | proteins.json |
| GPS1 individual max FC / band | 70.39 (70.386) / >250 kDa gel slice | proteins.json + live panel |
| GPS1 theoretical mass | 55.54 kDa · UniProtKB 2026_04 canonical, sequence v4 | protein-molecular-weights.json + live panel |
| Treatment | DW38 vs DMSO | live workbench header |
| Reference overlap with OCIAML3 | 376 of 419 proteins quantified | computed intersection + live interactome footer |
| Partner pooled FCs | COPS2 1.27 · COPS5 1.16 · COPS3 0.84 · COPS4 1.16 · COPS6 2.58 | proteins.json + live panel |
| GPS1 cross-link partners | COPS2 18, COPS5 11, COPS3 9, COPS4 7, COPS6 3 = 48 | cys-interactions.json |
| COP9 internal / external | 72 / 0; 14 of 15 pairs; missing COPS3–COPS4 | cys-interactions.json |
| COP9 chemistry split | 71 BMSO (PXD014673) + 1 DBrASO (PXD037443, COPS4–COPS6) | cys-interactions.json |
| Network size | 419 proteins · 739 pairs · 1,072 connections | cys-interactions.json |
| Study records | PXD014673: 81 source → 71 mapped + 10 ambiguous; PXD037443: 1,001 → 1,001 | brief / source tables |
| Hubs (unique partners) | RPL9 50, GAPDH 43, RPL23 42, RPL3 40, RPS16 37 | cys-interactions.json |
| DepMap RNAi top co-deps | COPS8 .51, COPS4 .50, COPS6 .47, COPS5 .47, COPS2 .46 | depmap-real capture |
| DepMap CRISPR top co-deps | SRD5A2 .38, COPS8 .37, COPS6 .33, EMG1 .32, PRB3 .29 | depmap-real capture |
| DepMap dependency | CRISPR 1334/1361; RNAi 590/711; COMMON ESSENTIAL | depmap-real capture |
| DepMap predictability | CRISPR 88.5th pct; RNAi 96.1st pct | depmap-real capture |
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
Their endpoint label is unresolved between COPS7A and COPS7B. Exact-accession mapping cannot assign them, so they remain in the source table but are not drawn as confirmed edges.

**"Why screenshots instead of live embeds for DepMap/BioGRID?"**
BioGRID sends X-Frame-Options (cross-origin framing blocked). DepMap requires a verified browser session that cannot be carried in a third-party frame. Both are shown as verified 2× page captures with full-resolution originals and direct links to the exact live pages.

**"What does the peak band '>250 kDa' mean?"**
The individual max fold change occurs in the experimental gel slice above 250 kDa — the high-molecular-weight end of the separation. The pooled metric has no band-position information at all. GPS1's canonical monomer mass is 55.54 kDa, so a >250 kDa peak is consistent with membership in a large complex; the cross-links supply the physical evidence, the band supplies the consistency check.

**"Is the theoretical mass measured?"**
No — it is computed from the canonical UniProt sequence (UniProtKB 2026_04, sequence v4), average unmodified mass. The panel labels it as theoretical, distinct from the experimental gel band.

**"One cell line only?"**
Yes — this edition ships OCIAML3 DIA proteomics. The atlas's structure (measurements + labelled reference layers + outbound evidence) is what carries to future datasets.

## Appendix C · Capture provenance & live links

- Product captures (redesign, verified 2026-12-06): `assets/full/redesign-panel.png`, `assets/full/redesign-interactome.png`. Live product: <https://jing1312.github.io/aml3-pathway-explorer/>
- DepMap captures: `assets/full/depmap-*.png` (3840×2160, verified 2026-12-05 via authenticated Edge profile). Live: <https://depmap.org/portal/gene/GPS1?tab=overview>
- BioGRID captures: `assets/full/biogrid-summary.png`, `assets/full/biogrid-network.png`. Live: <https://thebiogrid.org/109131/summary/homo-sapiens/gps1.html>
- Product panel captures: superseded by the redesign captures above (studio-light panel with theoretical MW, kDa band spectrum and DepMap/BioGRID/UniProt handoffs).
- Papers: <https://doi.org/10.1073/pnas.1915542117> · <https://doi.org/10.1021/acs.analchem.2c04986>
- Data generated: 2026-12-03 · cell OCIAML3 · assay DIA proteomics · FC metric Ratio/Equal normalized (min-imputed workbook).