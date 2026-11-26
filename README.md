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
