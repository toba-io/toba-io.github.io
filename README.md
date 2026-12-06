# Israel Owolabi — personal website

A static academic and engineering portfolio for **https://toba-io.github.io/**.

## Edit the site

No build tool or package installation is needed. Edit the HTML files directly:

- `index.html`: background, education, research experience and professional history.
- `research.html`: overview of the two research studies.
- `flow-battery-research.html`: main research, measured results, synthetic tests and expandable supporting evidence.
- `oxidation-state-study.html`: oxidation-state experiment, titration and its own media.
- `projects.html`: Reclaimer Labs, PV/storage, industrial and practical work.
- `reclaimer-labs.html`: MarginPilot product-building project.
- `software.html`: legacy redirect to Projects.
- `building.html`: legacy redirect to the Reclaimer project entry.
- `gallery.html`: legacy redirect to Projects; there is no combined gallery.
- `renewable-project.html`: the VetroSol media album (6 photographs and one full video).
- `*-media.html`: separate media albums for Topaz, Sharjah, tensor-train hoDMD, Flora Wand, battery siting, storage models, and StressBoard.
- `assets/style.css`: colours, typography, and responsive layouts.
- `assets/site.js`: mobile navigation, battery illustration, and photograph viewer.
- `assets/battery.mjs` and `assets/battery.css`: interactive homepage flow-battery schematic, charge trace, and playback controls.
- `assets/videos/`: complete silent H.264 MP4 videos encoded at 2× speed, looped when played.

Keep the navigation/footer consistent across pages. Update the footer date, research dates, and `sitemap.xml` when adding substantial work. Published work should be identified separately from internal reports, course drafts, and work in progress.

The photographs are optimised WebP copies without camera metadata. The originals are untouched. Report images retain their source context. The final Sharjah PV/ESS course report is available for download and credits co-author Mariya Sokolovskaya; the full internal research reports are not distributed here.

## Preview and check

```powershell
py -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/`. If `py` is unavailable, use your Python executable.

```powershell
py scripts/check_site.py
node scripts/check_battery.mjs
node scripts/check_autoplay.mjs
```

## Publish

**Review before publication (Israel, 19 November 2026):** prepare changes locally and keep the localhost preview available for Israel to review. Do not push to GitHub or otherwise publish until Israel explicitly approves that revision. This supersedes automatic publication after edits.

This repository uses GitHub Pages: deploy from the `main` branch, repository root. `.nojekyll` bypasses Jekyll processing. Commit and push edits to update the public site.

```powershell
git add .
git commit -m "Update portfolio"
git push origin main
```

There are no server dependencies, analytics, contact-form services, or API credentials in this repository. Google Fonts supplies the web fonts; system fonts are the fallback. Contact links go to the public GitHub profile.

## Source basis for the first version

- September 2026 digital-twin report and thesis progress as of 21 October 2026.
- Supplied PV/storage course-report draft (Figures 6 and associated tables).
- Public repositories under `toba-io` and the Reclaimer Labs product site.
- Selected personal photographs supplied for this portfolio.

The reference for the academic structure was [Akinrinsola J. Agbelusi’s website](https://berry-szn.github.io/). This site uses original markup, styling, and copy.

## Animation and media notes

The homepage animation is an accelerated explanatory schematic, separate from the calibrated thesis model. Electrolyte volume remains constant; tint represents changing vanadium oxidation state. Charging and discharging reverse electron flow and the direction of the charge trace. The circulation slider changes visual particle speed. Rest holds charge constant in this simplified illustration. Playback pauses offscreen and when the tab is hidden; reduced-motion users start paused.

The gallery reflects the supplied project context: plant monitoring/control, renewable-energy work with friends, Topaz industrial immersion, storage-model coursework, lithium-lab visits, Nigerian National Youth Service, church, and everyday life. Lithium-lab visits are distinguished from original flow-battery research. HEIC photographs are converted to WebP; the industrial-poster contact line is obscured in its public copy. Complete videos are encoded at 2× speed, have no audio or location metadata, and automatically play silently on a loop when at least 25% visible. They pause offscreen or in a background tab; reduced-motion visitors retain manual playback. All three lithium-lab videos are included. Original media is unchanged.

The NYSC image uses an SVG viewport to crop the right-hand side of the original photograph without regenerating faces or changing the source pixels. The VetroSol album keeps six photographs and the full video. Of the three similar photos with the same friend, only IMG_0516.JPG is used across the site. StressBoard is described as a team prototype and links to the shared presentation; private repository and workspace links are omitted from the public pages.

Additional project context: [Israel’s LinkedIn profile](https://www.linkedin.com/in/israel-owolabi-031867381/).

The research page and gallery include the laboratory's VRFB cell assembly in Autodesk Fusion, highlighting 3D CAD and assembly-modelling skills. The selected Fusion render screenshot is preserved at full resolution in a lossless WebP copy and paired with the corresponding physical cell (IMG_0577.JPG).

## 27 October 2026 update

The ongoing renewable-energy collaboration is featured before the completed Sharjah course project, with a high-level description and private technical details omitted. The final Sharjah report confirms the existing numerical results; its comparison chart is Figure 7. Research context reflects the thesis log through 26 October, and the supplied 21 October manuscript abstract is featured with an explicit draft label. Internal progress records and full manuscript PDFs are not included in the public assets.

## 29 October 2026 update

The research page records the experimental phase begun on 28 October: an ESP32/ADS1115 reader with two colour sensors, a Fusion-designed and 3D-printed stand for the IKA PETTE vario 100–1000 µL micropipette, and a ten-cycle oxidation-state experiment with camera and colour monitoring. Four complete source clips (IMG_1635, IMG_1636, IMG_1640, IMG_1642) are silent H.264 MP4 copies encoded at 2× speed, using the existing in-view playback logic. The originals are unchanged. Reader calibration and experimental analysis remain pending. The reader and analyzer are presented as complementary tools, with purpose and stage described; cost estimates and budget references are omitted. Home and Gallery link to the experimental update.

## 31 October 2026 organisation update

Software and Building share one page and navigation item. Project-page links lead only to that project's media; the full Gallery combines those albums and the existing research and personal collection, with Life & Community first, Projects & Industry next, and the lab collection last. Albums reuse the existing photo viewer and silent in-view video playback. The newer local Flora Wand description is preserved.

## 9 November 2026 media and process update

Research and Gallery include five new laboratory assets: the IKA micropipette in its printed stand (IMG_1782), reagents (IMG_1792), the reference electrode (IMG_1789), a Rigol bench comparison of the reader (IMG_1803), and potential-monitored titration (IMG_1795). Photos are optimised WebP copies; both full silent videos run at 2× speed with metadata removed and the existing in-view playback controls. Originals are untouched.

Process descriptions use the supplied Titration_SoC_procedure_EN document and VRFB_AOS_variation_plan_v3 workbook. Titration provides independent validation of colour-based SoC, rather than calibration of the colour model. The six-condition AOS series is a plan; the workbook contains placeholders and an example log, not completed results. No titration results or internal source documents are published. The voltage comparison is an initial check, not a validated full-range accuracy claim.

Projects and the renewable album explain the VetroSol hybrid concept and link to its public project site. Israel’s field installation role remains separate from the team’s published CFD and wind-tunnel work. No prototype performance figures are presented as measured field performance.

### Media ordering preference

Keep related experiments grouped and show progress from earlier work to later work within each group. New media goes at the bottom of its own segment, introduced by the reason for the next step. Research now shows the original pipette/CAD and printing before the finished stand, initial voltage checks before the Rigol comparison, and titrant preparation/visual endpoints before potential-monitored titration. Gallery follows the same chronological subject groups. Preserve all earlier media.

## 10 November 2026 project attribution correction

IMG_0495, IMG_0496 and IMG_0497 belong to a different project, not VetroSol (confirmed by Israel). Their WebP copies are omitted from the VetroSol album and the corresponding Gallery grouping. Do not reintroduce them as VetroSol media. Source files are retained.

### IKA stand completion and presentation correction

The stand was finished on the same day it was printed, not on 9 November; that is the date of the later photograph (Israel, 10 November). The micropipette media forms one two-column group: packaging and CAD on top, followed by the combined printing video and then the finished-stand photo. The combined clip preserves both full 2x clips, first layers (IMG_1636) then the later printing stage (IMG_1640), without another speed change.

### Public copy preference

Keep website text concise and useful to visitors. Do not publish explanations of factual corrections, upload dates or when a photograph was taken unless the timing is relevant to understanding the work. Keep such context in these internal notes; use simple subject captions on the website.

### Research date display

On Research, show calendar dates only in the “Where things stand” timeline. Omit dates elsewhere on that page. This preference does not apply to other pages.

### Describe the work directly

Public descriptions should explain the activity and its purpose, rather than announcing media updates. Avoid “new video”, “new photographs”, “latest update” and similar wording that becomes stale. Keep update chronology in the Research progress timeline and internal records.

## 13 November 2026 reader media

Added IMG_1810.MOV to the OCV reader project page and its Gallery group, after the existing voltage checks. The full clip shows the live OCV/colour display and bench setup. Its public copy is silent H.264 at 2× speed with camera metadata removed, using the existing in-view playback controls; the original is untouched. Before editing, the checkout was fast-forwarded to 5547226 (Topaz video removal) and all 95 live pages/assets matched the local files, with text line endings normalised.

## 14 November 2026 enclosure build and Sharjah report

The reader project and Gallery show the perfboard assembly (IMG_1840), enclosure sketch (IMG_1845), supplied Fusion screenshot, printing (camphoto_1804928587), and final assembly (IMG_1942). Self-contained SVGs add numbered vector callouts over the original photo copies without regenerating hardware. The final assembly identifies the ESP32 and ADS1115 as inside the enclosure. Public copy distinguishes this completed packaging from the planned second reader with two OCV channels and redesigned light-sensor housings. These changes do not establish improved electrical accuracy, waterproofing or chemical resistance. Originals remain unchanged; camera metadata is removed from optimised copies. The timeline date records this update, not a confirmed fabrication date.

The supplied eight-page final PV/ESS report is available directly under assets/documents, linked from Projects and the Sharjah album with Israel Owolabi and Mariya Sokolovskaya credited. This supersedes the earlier decision not to distribute the full course report; other internal reports and manuscript files remain excluded. All 97 pre-edit live pages/assets matched the checkout.

## 19 November 2026 research results

Israel confirmed that the Nafion-117 record is the first run of the controlled three-membrane comparison. Research and Home now describe the study as underway, with the first run complete and initial analysis available. The measured protocol (0.4 A, 4 cm2, 35 mL, 30 s rests, no polarisation curves) replaces the earlier proposed conditions in the main-study summary. The capacity comparison uses loop cycle 1 (1.009 Ah) through cycle 51 (0.132 Ah), excluding conditioning. The remaining membranes are planned; no completed cross-membrane conclusion is claimed. The 300-set model check does not explain the full loss within its tested ranges, and copper-related mechanisms remain unconfirmed and are not presented as a result.

The earlier protocol-design simulation is retained before the controlled He-style synthetic test, based on current_study/synthetic_study/1_he_synthetic_test.ipynb and the corrected 18 Nov progress entry. Five known parameter sets and two starts compare least squares, an Adam-plus-L-BFGS variant and L-BFGS-only PCDNN. The parameter-error figure shows the Adam variant and is labelled accordingly; the text distinguishes the all-six-parameter recovery by L-BFGS-only with polarisation curves. Four complete source figures from the two notebooks are copied as lossless WebP assets with dimensions and accessible captions. No raw data, internal notebooks, progress files or manuscript PDFs are published.

## 19 November 2026 navigation and profile restructure

Israel requested only Home, Research and Projects, with no public-code section and no combined gallery. This supersedes the earlier Software & Building and combined-gallery organisation. Home is a readable profile of his background, education, research and work experience, not a downloadable CV. Academic facts follow the saved CV template and current experience record; the MSc is in progress, without an asserted defence date. The homepage battery demonstration and mixed personal gallery are removed from the rendered page.

Research now has exactly two project-style entries. The main study has flow-battery-research.html, with the measured Nafion-117 record and current synthetic test first; earlier simulations, model foundations/cell design and the earlier writing are expandable. The oxidation-state study has oxidation-state-study.html, with its own experiment and titration media. Sampling-tool media is available in an expandable section. Both link to the existing OCV reader project instead of repeating its build gallery. Reclaimer/ MarginPilot is under Projects with reclaimer-labs.html. Other project albums retain only their own media. Navigation and footer links to the combined gallery and public repositories are removed from every page. Old software, building and gallery URLs redirect to Projects; old research fragments route to the appropriate study. Original media files are retained.

## Main research narrative order (19 November 2026)

Israel requests a chronological account without explicit calendar dates: model foundations and measured fits, Simulink structure, CAD and physical cell, then the current synthetic study, then experimental dataset analysis. These sections are visible directly. The older protocol-design identification study on a different dataset, earlier manuscript/report listing and dated progress timeline are removed from this page. Current results are limited to 1_he_synthetic_test.ipynb and 1_naf117_data.ipynb, plus the clearly scoped model-fade check already recorded. Synthetic figures include the known-truth data, voltage replay, parameter errors and loss map; a true-versus-estimated table uses the notebook's saved results_headline.csv (set 0, centre start, approaches A/C). The measured section includes all four notebook plots and a selected-cycle table sourced from cycle_summary.csv. No fits or notebooks are rerun, and no raw notebook or dataset is published.

## 7 December 2026 main-research update

Israel asked for a shorter Nafion-117 account focused on key results, the new plate media, and the synthetic study brought to at least stage 2. This supersedes the 19 November choice to show all four measured plots and both synthetic tables.

- **Nafion 117:** protocol, the 87 % fade (cycles 1 to 51), the 0D model's limit of about 56 % over 300 parameter sets, and the disassembly finding. Israel stated that the previous plate let electrolyte reach the current collector; copper as a cause of the fade is stated as unconfirmed. Only the capacity/efficiency figure stays; the voltage-time, selected-curve and rest/OCV figures and the selected-cycle table are off the page, their files retained.
- **New media** (originals untouched, metadata removed): camphoto_1254324197 (collectors after the Nafion-117 run), IMG_2253.MOV (CNC milling of the new bipolar plates for the main and OCV cells, made with Ilya Khristoforov from material of an old disassembled industrial setup), camphoto_758783491 (collectors after the next test). Photos are 1125 × 1500 WebP. The clip is silent H.264 at 2× speed, 720 × 1280, 30 fps; it is OpenH264 Constrained Baseline because the only ffmpeg on this machine (Ansys) has no libx264. The three items sit in one row on desktop (`.three-media`, one CSS rule) and stack on mobile.
- **Synthetic study:** stage 1 condensed to one paragraph and the loss map (known-truth data, voltage replay, parameter-error figures and the true-versus-estimated table are off the page, files retained). Stage 2 comes from the Thesis PROGRESS entries of 20 Nov (d, e) and 21 Nov (a), with `figures/3_pcdnn_test/test_error_vs_true.png` as `synthetic-stage2-test-errors.webp`. Stage 3 is named as underway without numbers, because its results are meant for a conference paper; add them only if Israel asks.
- `scripts/check_autoplay.mjs` fails on the `location` redirect block that the 19 November restructure added to `site.js`; this predates the update and was not changed.
