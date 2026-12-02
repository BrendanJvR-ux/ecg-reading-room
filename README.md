# ECG Reading Room

An ECG interpretation trainer. Read a 12-lead, commit to a diagnosis, then see the systematic read, why each wrong answer is wrong, and an anatomical plate showing where the pathology sits.

**Play it:** https://brendanjvr-ux.github.io/ecg-reading-room/

Plain HTML, CSS and JavaScript with Canvas 2D and inline SVG: no build step, no dependencies. Fonts (IBM Plex) load from Google Fonts.

## Cases

1. Inferior STEMI (right coronary artery)
2. Atrial fibrillation
3. Anterior STEMI (proximal LAD)
4. Complete heart block
5. Ventricular tachycardia
6. Acute pericarditis
7. Atrial flutter with 2:1 block
8. Wolff-Parkinson-White pattern
9. Pulmonary embolism
10. Posterior STEMI

## How it works

- **ECG engine:** each wave is a Gaussian heart vector projected on the lead axes (frontal and horizontal plane), so axis and lead relationships stay consistent. Pathology is added as per-lead modifiers (ST shift, T-wave scale, Q waves). Rhythms are built from independent atrial and ventricular event trains, which is how heart block and AV dissociation are drawn, with a separate saw-tooth generator for flutter and a delta-wave beat for pre-excitation. Tracings are seeded, so each case looks the same every time.
- **Paper:** 25 mm/s, 10 mm/mV, 3x4 layout plus a lead II rhythm strip. Calipers measure an interval and its rate. After you answer, annotations mark the key leads, P waves or R-R intervals.
- **Anatomy plates:** SVG drawn in code: anterior view with coronary arteries, cardiac veins, territory tints and the occlusion site; short-axis slice with the six chest electrodes around it; four-chamber section with the conduction system, scar or atria; a posterior view of the left atrium with the pulmonary veins and oesophagus; an opened right atrium for the flutter circuit, and a frontal-plane heart with the limb leads as arrows.
- **Lead correlation:** every plate marks which ECG leads face each wall (red: main abnormality, blue: reciprocal or supporting, grey: not involved), and each case ends with a table of lead groups, what they look at, and what they show in that case.

## Adding a case

Add an entry to `CASES` in `index.html`: vignette, options (one with `ok:true`), the systematic read, teaching points, lead annotations (`hl`), the anatomy plate settings (`anat`) and an `ecg` block (`seed`, a rhythm `build` function and per-lead `mods`).

## Disclaimer

The tracings are simulated from a simplified vector model, and the plates are schematic. This is a teaching aid, not a clinical reference.

## Interactive management

Switch **Interactive management** on in the header and pick **AHA/ACC** or **ESC**. After you answer the diagnosis, each case continues as a short management scenario (3–4 decisions): drugs, reperfusion strategy, pacing or cardioversion, disposition and long-term plan. Each step is scored against the guideline you chose, shows what that guideline says (and its name and year), and explains why the other options are wrong. STEMI cases run a reperfusion clock against the AHA (first medical contact to device, or door to needle) or ESC (diagnosis to wire crossing, or to lysis) target. Correct decisions update the ECG (reperfusion, cardioversion, pacing, ablation) and you can toggle between the presenting and after-treatment tracing. The results page totals your management score per guideline.

Sources used: 2025 ACC/AHA/ACEP/NAEMSP/SCAI ACS; 2023 ESC ACS; 2023 ACC/AHA/ACCP/HRS AF and 2024 ESC/EACTS AF; 2025 AHA adult ALS and 2018 ACC/AHA/HRS bradycardia with the 2021 ESC pacing guideline; 2025 AHA ALS and 2017 AHA/ACC/HRS ventricular arrhythmia with the 2022 ESC ventricular arrhythmia guideline; 2015 ACC/AHA/HRS and 2019 ESC SVT; 2026 AHA/ACC and 2019 ESC pulmonary embolism; 2025 ESC myocarditis and pericarditis (there is no AHA/ACC pericarditis guideline, so the ESC text is shown in AHA mode). The text is paraphrased from memory of these guidelines plus what could be read online, several guideline pages were not accessible, and classes of recommendation are mostly omitted: check the full text before relying on any step. The data lives in the `MG` object in `index.html` and is easy to edit.

## Occlusion Lab

`occlusion-lab.html` is a second page: a 3D heart (three.js, loaded from a CDN) with the coronary tree. Click or drag along any artery to place a blockage and the muscle downstream turns purple, the 17-segment map fills in, and a live 12-lead ECG redraws as you drag.

- **Model:** the ventricles are sampled as about 4,500 points of muscle, each owned by its nearest artery. A blockage starves every point downstream of it (branches that leave the artery beyond the block go with it). The injury is a set of dipoles pointing out through the wall, and each lead's ST shift is the field those dipoles make at that electrode (near-field for V1-V6, far-field for the limb leads). Gains are calibrated once against a reference anterior and inferior block.
- **Controls:** complete (transmural, ST elevation with reciprocal depression) or partial (subendocardial, ST depression with aVR elevation); a time slider from hyperacute to old infarct (T waves, ST, Q waves); heart rate; the 15 AHA coronary segments as buttons; click a segment in the bull's-eye to block its supply.
- **Conduction:** a block on the proximal RCA also cuts off the SA and AV nodal arteries, so the rate slows and the PR lengthens.
- **Dominance:** a toggle switches between three hearts. Right-dominant: the RCA gives off the posterior descending and posterolateral branches and the AV nodal artery. Co-dominant (balanced): the RCA gives the posterior descending artery and the AV nodal artery, and the circumflex gives the posterolateral branch. Left-dominant: the circumflex runs on to the crux and supplies both, and the RCA is short and mainly feeds the right ventricle. The tree, muscle ownership, segment buttons, AV-block effect and clinical notes all rebuild. A left-dominant circumflex also has a ramus intermedius over the anterolateral wall, so a proximal circumflex block (before the marginal branches) gives lateral elevation (I, aVL, V6) on top of the inferior and posterior changes, while a block beyond the marginals spares the lateral wall. Septal injury is weighted down on the surface ECG, since it sits between two cavities.
- **Limits:** a simplified dipole model: a teaching aid, not a clinical tool.

## Code Room

`code-room.html` is a hands-on resuscitation simulator: a live bedside monitor streaming a lead II ECG, a defibrillator (energy, sync or asynchronous, charge, shock), a transcutaneous pacer (rate and output, with electrical and mechanical capture), CPR with compression artefact, IV access, oxygen and ventilation, 16 drugs with doses, and actions such as vagal manoeuvres, blood gas, pulse checks and a 12-lead.

- **Scenarios:** unstable VT with a pulse, VF arrest from an anterior STEMI, symptomatic complete heart block, PEA from hyperkalaemia, regular narrow-complex tachycardia, and torsades de pointes. Each is a small state machine: the patient deteriorates if you wait, shocks succeed or fail by energy and number, an unsynchronised shock on VT with a pulse can cause VF, sync mode refuses to fire without an R wave, shocking PEA or asystole is flagged, adenosine causes a brief asystole, and so on.
- **Scoring:** a debrief lists objectives met, harmful actions and a score, against either the AHA (2025 ACLS) or the ERC (the resuscitation guideline used in Europe; the ESC has no resuscitation algorithm of its own) energies, drug doses and timing. The summaries are paraphrased, several source pages could not be read directly, and the page says so: check the full guidelines before relying on any of it.
- **Controls:** pause, 1x/2x/4x speed, optional beep, rhythm label on or off, and a hint button. Best scores are remembered per scenario and guideline in the browser.

## ABG Lab

`abg-lab.html` is a page for arterial blood gases, with three tabs and a mmHg/kPa switch for pressures.

- **Cases:** 19 fictional patients in three levels: single disorders, compensation and oxygenation, and mixed or hidden disorders (for example salicylate toxicity, a normal-looking gas that hides alcoholic ketoacidosis, a diabetic ketoacidosis patient who is tiring, carbon monoxide and methaemoglobinaemia). Each shows the clinical picture and a blood gas printout, then asks the questions an examiner expects: oxygenation, pH, primary disturbance, compensation, anion gap, delta ratio and a final diagnosis. Every step is scored (a hint costs half a point) and explained with the worked numbers. A finished case adds an acid-base map and teaching points, and best scores are remembered in the browser.
- **Interpreter:** type any gas (pH, PaCO2 and HCO3 are enough; PaO2, FiO2, sodium, chloride, albumin, lactate, COHb, MetHb and age are optional) and get the same worked interpretation, summary chips, a list of causes to think of, and the map. It warns about numbers that disagree with each other or are outside the range seen in life.
- **Reference:** the method, normal values, compensation formulas, anion gap and delta ratio, oxygenation, and lists of causes.

How it works:

- **Consistency:** the pH, PaCO2 and HCO3 are checked against each other with Henderson-Hasselbalch ([H+] = 24 x PaCO2 / HCO3). A missing value is calculated from the other two.
- **Primary disturbance and compensation:** the primary disorder is the one that explains the side of 7.40 the pH is on. Compensation is then compared with Winter's formula (PaCO2 = 1.5 x HCO3 + 8, +/-2), the expected PaCO2 in metabolic alkalosis (40 + 0.7 x (HCO3 - 24), +/-5), and the expected HCO3 in respiratory disorders (acute: +1 per 10 mmHg rise or -2 per 10 mmHg fall; chronic: +3.5 or -4.5; +/-2). A mismatch is reported as a second disorder, and two disorders that push the pH the same way are reported as mixed.
- **Anion gap:** Na - Cl - HCO3, corrected by 2.5 for each 1 g/dL that albumin is below 4.0. A raised gap gets a delta ratio (below 0.4, 0.4-0.8, 0.8-2, above 2, or a bicarbonate that is not low, which means a concealed metabolic alkalosis) and a comparison with the lactate.
- **Oxygenation:** the alveolar gas equation (R = 0.8) and an expected A-a gradient of age/4 + 4 on air, PaO2/FiO2 on supplemental oxygen, and a warning that the PaO2 and a pulse oximeter cannot be trusted when COHb is 5% or more or MetHb is 3% or more.
- **Acid-base map:** pH against log PaCO2 with lines of constant HCO3 and the expected bands for each simple disorder, so a mixed disorder shows up as a point outside every band.
- **Checks:** `window.__abg.selfTest()` re-runs every case through the engine against hand-written expected answers.

The formulas are widely used teaching approximations, thresholds differ between sources and laboratories, and the cases are fictional. It is an educational tool, not a medical device: interpret every gas in its clinical context and follow local protocols.

## LFT Lab

`lft-lab.html` is a page for liver function tests, with three tabs and an SI / US switch (bilirubin and creatinine in µmol/L or mg/dL, albumin in g/L or g/dL).

- **Cases:** 19 fictional patients in three levels: recognise the pattern, find the cause, and severe or tricky (Gilbert syndrome, haemolysis, an exercise-related AST rise, MASLD on a statin, hepatitis A, PBC, alcohol, autoimmune hepatitis, cholestatic drug injury, cholangitis, cholestasis of pregnancy, haemochromatosis, paracetamol liver failure, ischaemic hepatitis, TB-drug injury meeting Hy's law, Wilson disease, decompensated cirrhosis, pancreatic cancer, HELLP). Each shows the story and a lab printout, then asks for the pattern, the synthetic function, the bilirubin type, the FIB-4 or Child-Pugh class where relevant, the diagnosis and the best next step. Every step is scored (a hint costs half a point) and explained; a finished case adds the red flags, a chart of each result as a multiple of its upper limit, a pattern map and teaching points. Best scores are remembered in the browser.
- **Interpreter:** type any panel (even a single result) plus optional extras: direct bilirubin, INR, albumin, platelets, LDH, CK, creatinine, sodium, age, sex, ascites, encephalopathy, a haemolysis screen and a few context ticks (alcohol, new drug, pregnancy, fever, shock, known cirrhosis). The upper limits of normal are editable. The report gives the pattern, severity, ratios, bilirubin type, synthetic function, fibrosis and severity scores, red flags, things to think of and typical next steps.
- **Reference:** the method, reference ranges, patterns and the transaminase bands, ratios and clues, bilirubin, synthetic function, scores, red flags and pitfalls.

How it works:

- **Pattern:** R = (ALT / ULN) / (ALP / ULN): 5 or more hepatocellular, 2 or less cholestatic, in between mixed. When the enzymes are all below 2x ULN the ratio is unreliable and the pattern is reported as minor enzyme changes; isolated AST, GGT and bilirubin patterns are recognised separately. GGT tells hepatobiliary from non-hepatic ALP.
- **Severity:** transaminase bands follow the 2017 ACG guideline (borderline below 2x ULN, mild 2-5x, moderate 5-15x, severe above 15x).
- **Function:** INR and albumin classify synthetic function as preserved, borderline or impaired, and a prolonged INR in cholestasis with a reasonable albumin is flagged as probable vitamin K deficiency.
- **Red flags:** Hy's law, acute liver failure (INR 1.5 or more with encephalopathy), severe acute injury with coagulopathy, Wilson disease in liver failure (ALP:bilirubin below 4 and AST:ALT above 2.2), ischaemic hepatitis and the ALT/LDH ratio, a muscle source for the AST, cholangitis, pregnancy-specific causes and possible alcoholic hepatitis.
- **Scores:** FIB-4 (with the age-65 cut-off) and APRI, Child-Pugh, and MELD, MELD-Na and MELD 3.0 when cirrhosis is ticked.
- **Checks:** `window.__lft.selfTest()` re-runs every case through the engine against hand-written expected answers.

The formulas are widely used teaching approximations, thresholds differ between sources and laboratories, and the cases are fictional. Several thresholds (including the MELD 3.0 formula and the Hy's law, FIB-4 and Wilson ratios) were checked against published sources, but the narrative content is written from general knowledge and should be checked against current guidelines before any real use. It is an educational tool, not a medical device: interpret every result in its clinical context and follow local protocols.

