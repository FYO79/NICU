# NICU Duty Sheet – v2 changes

Upload to GitHub next to your existing files: `index.html`, `sw.js`, `refdata.js`, `tools/make_refdata.py`
(`manifest.webmanifest` and the icons are unchanged). `sw.js` is now `nicu-duty-v13` and caches `refdata.js` for offline use.
Old saved babies open normally (old BGA times are split into date + time automatically).

## Reference tables (needed for centile curves)
Charts and the blood-pressure plot work now and show the baby's points; **centile curves and P / z labels appear once `refdata.js` is filled**.
- WHO 2006: download the 6 CSVs (weight, length, head circumference; boys, girls) from the CDC "WHO Growth Charts Data files" page.
- Fenton 2013: the LMS / percentile data come from Dr Tanis Fenton (University of Calgary Fenton chart page). One CSV per sex and measure.
- BP: one CSV per source (Zubrow 1995, van Zadelhoff, Elsayed, Kiss) – columns in the header of `tools/make_refdata.py`.

    python3 tools/make_refdata.py --who who_folder --fenton fenton_folder \
      --bp "zubrow|Zubrow 1995|pma|Zubrow AB et al. J Perinatol 1995;15:470-479.|zubrow.csv" > refdata.js

## Where each request went
1. Head circumference + length boxes (birth and current) in Patient; new **Growth & centiles** section: auto-saved series, 3 charts, centile / z table, references.
   Preterm = Fenton 2013 by PMA (22–50 wk), then WHO by corrected age after 50 wk; term = WHO by age.
2. Nationality (and drug names): suggestions start with the letters typed.
3. Antenatal: antibiotic course + details, Antenatal US.
4. Medicines (Infection, Other medications): name, dose, unit, per kg/dose/day/h/min, interval, with per-dose and per-day maths and usual unit/interval hint (no doses suggested). Caffeine has per + interval.
5. BGA: date on top, time under it.
6. Ventilation / inotrope logs: changes within 3 minutes share one row.
7. BP: recorded automatically from SBP/DBP, plotted on the chosen reference (without tables: MAP vs "MAP = GA" rule-of-thumb line).
8. Gastric aspirate (GA): amount + colour options.
9. Fluid balance: automatic (intake − urine output × 24 − other losses; insensible loss not counted).
10. ROP: first exam, last exam, finding, action, follow-up weeks → next exam date.
11. HIE / "whole body cooling": Thompson table (9 items, total /22), Sarnat criteria, cooling start/end, duration, age at start, method.
12. Neurological examination: consciousness, tone, posture, movements, Moro, suck, grasp, fontanelle, pupils, cry, head, reflexes, cranial nerves.
Handover and work-plan cards include all the new data.

## Update 3 (v14)
- Antenatal: **Maternal illnesses** (DM, HTN, pre-eclampsia, other). Included in the handover.
- Birth: if delayed cord clamping = **No**, a **cord milking** box appears with advice (can be considered from GA 28 wk; not advised below 28 wk).
- Thompson score: items and points follow the MDApp calculator; bands 0–10 mild, 11–14 moderate, ≥ 15 severe.
- **BP centiles are now loaded** from the EPIQ guideline you sent: Zubrow 1995 by corrected age, Zubrow 1995 day 1 by GA, Kent 2007 term days 1–4. Default "Auto" picks the right table from age and GA. The "MAP = GA" line was removed (the guideline says MBP < GA alone is not a valid hypotension definition).
- Still missing: Fenton 2013 and WHO 2006 numbers (the PDFs you sent are charts, not data), van Zadelhoff and Kiss BP tables.
- sw.js is now `nicu-duty-v14`.

## Update 4 (v15)
- Growth section and charts removed. Patient > Measurements now has a **centile box next to each value** (birth and current weight, length, head circumference) for manual entry. Centiles appear in the handover.
- New last section **Preparing for discharge**: measured-on date, weight, length, head circumference, each with a centile box. Included in the handover.
- Blood pressure reference: **Zubrow 1995 is the default** (day-1 table by GA for readings in the first 24 h, corrected-age table afterwards). Other options: **Elsayed / EPIQ 2022** and **van Zadelhoff** (tables not loaded yet).
- `refdata.js` now holds only the BP tables. `tools/make_refdata.py` and the Fenton / WHO files are no longer needed.
- sw.js is `nicu-duty-v15`.

## Update 5 (v16)
- "Growth notes" label shortened. Maternal blood group moved to Maternal investigations.
- Blood pressure centiles removed (SBP / DBP / mean boxes stay). `refdata.js` is no longer used: delete it from GitHub.
- Gastric aspirate: amount typed manually (ml) + a colour box with suggestions. Old entries are carried over.
- Neuro exam: removed Moro, suck / swallow, grasp, cry and cranial nerves (the Thompson table is unchanged).
- "Preparing for discharge" section removed.
- Handover card now shows four SBAR sections (Situation, Background, Assessment, Recommendation), each with its own Copy button. The full text is under "Full text to copy".
- sw.js is `nicu-duty-v16` (no longer lists refdata.js).

## Update 6 (sw v17)
- Removed current weight / length / head-circumference centile boxes (birth centiles kept).
- Caffeine: dose now has a visible unit selector (mg / mcg), then per (/kg/day, /kg/dose) and interval.
- Fluid balance now in total ml per 24 h (also shown as ml/kg): intake (ml/kg/d x weight) minus urine (ml/kg/h x 24 x weight) minus listed losses. Losses: up to 3 rows, choose type (drain, chest drain, stool, gastric aspirate, NG/OG, stoma, other) and enter ml/24 h. Needs weight (current, else birth).

## Update 7 (sw v18)
- Losses reduced to 2 rows (type + ml/24 h).
- Lines & tubes: line/tube type is now a pick-list (UVC, UAC, PICC, PIV, ETT, NG/OG, chest drain, catheter, etc.) with insertion date and day count.
- Blood investigations: added nRBCs (blood count) and D-dimer, Fibrinogen (coagulation).
- New Consultations section: speciality list (surgery, neurology, neurosurgery, haematology, cardiology, etc.), requested/seen dates, reason/recommendations; appears in the handover and bed card (flagged if not yet seen).

## Update 8 (sw v19)
- Patient: all boxes in a row now have the same height (sex level with name/ID); GA weeks/days boxes bigger.
- Antenatal: MgSO4 moved down; intrapartum antibiotics beside antenatal antibiotic course.
- Birth: cord-milking advice note removed; Apgar 10/15/20 min boxes appear only if any Apgar < 6.
- Respiratory: SIMV + PS mode (adds PS box); Vt/kg only in VG modes (removed from A/C, SIMV, PC...).
- PPHN/pulmonary hypertension in diagnosis/problems/echo: BGA table adds FiO2, MAP, SpO2 rows and automatic OI (arterial pO2; values < 30 read as kPa) and OSI.
- Cardiovascular: PDA size (mm).
- Neuro: 3 anticonvulsant rows (drug, loading, maintenance, interval) shown for HIE or seizures; cooling methods 33.5 / 34 / 34.5; CFM and cerebral NIRS connected (+ rSO2); multi-organ box removed; Sarnat staging table (fill in, stage appears above, like Thompson).

## Update 9 (sw v20)
- Layout: sections are no longer split into two columns on wide screens; each section now spans the full page width, so boxes are wider and their contents easier to read.
- Boxes in each section have a larger minimum width (180 px instead of 140 px).
- Print / PDF layout unchanged (still 2 columns to fit two A4 pages).

## Update 10 (sw v21)
- Apgar: the 10 / 15 / 20 min boxes appear only when the 5-min Apgar is below 6 (values already entered stay saved and in the handover).
- All boxes (text, number, date, pick-lists, calculated) now have the same height everywhere, and boxes in a row are aligned at the same level.

## Update 11 (sw v22)
- PDA course: when Paracetamol / Ibuprofen / Indomethacin is chosen, boxes appear for dose (mg/kg/dose), interval, start date and course length (days), with automatic "Day x of n" and last day. While running it also appears in Current medications. Surgical ligation / device closure shows date of intervention + details.
- Antenatal: separate nationality boxes for mother and father. Steroids received: steroid (Betamethasone / Dexamethasone / other) and dose / regimen boxes. Antenatal antibiotics: several courses can be added (+ Antibiotic course), each with details; an old single course is carried over.
- Birth: Indication / details box made longer.
- Blood gases: Action row removed.
- Fluids: Total intake = IVF + feeds. Fill any two and the third is calculated (the two boxes typed last are kept, the other is worked out). NPO feeds count as 0.
- Jaundice: TSB time is now a date-and-time picker.
- ROP: Action date (for treatment / treatment planned) and an automatic ROP log of exam dates, findings and actions (also in the handover).
- Lines & tubes: inserted date, removed date and number of days; automatic Lines log. Removed lines leave the work plan and show under "Removed lines" in the handover.

## Update 12 (sw v23)
- Birth: if delayed cord clamping is No, < 30 s or 30–60 s, a "Reason" box appears with suggestions (e.g. baby not vigorous / needed resuscitation per NRP, maternal haemorrhage, abruption, cord avulsion, indicated but not done); you can also type. The reason shows in the handover.
- Feeds: route option Gastrostomy (G-tube).
- Infection: culture site, organism (suggestions or type your own) and date positive; culture notes box kept. Positive organisms are flagged on the work plan and appear in the handover.
- Lines: days now shown in a box (Day n while in place, total days once removed).

## Update 13 (sw v24)
- Fluids: new IV fluid type **Dextrose + Aminoplasmin**. With Dextrose only or Dextrose + Aminoplasmin the Electrolytes / additives box is hidden.
- New **Fluid & feed change log**: total intake, IVF, fluid type, dextrose, Aminoplasmin, feeds, feed type, route and interval changes are logged automatically.
- All logs (ventilation, inotropes, fluids, antibiotics, lines, ROP): tap the time to correct when a change really happened; **+ Entry** adds a change by hand, so several changes on the same day each get their own time.
- Inotropes: next to DC, a **New dose + At time + Change** box records a dose change at the time it was made (blank time = now). DC also uses that time.
- Birth: **Admission** date & time and Admitted from (PNW, LR, OT, paediatric ward, paediatric emergency, private / other hospital). For private / other hospital: hospital name and a large box for the referral details.
- **Hide empty boxes** (button at the top of each baby): for the chosen shift date only boxes with data are shown, and empty sections disappear. Next day everything shows again; tap **Show empty boxes** any time.
- Lines & tubes moved under Abdomen & renal; inserted / removed now take date **and time**.
- New **Transfusions** section after Investigations: PRBCs, FFP, platelets, IVIG, cryo, albumin, exchange; date & time, dose, unit, notes, number (#1, #2…) and a "received so far" count per product.
- Infection: cultures are now a list (site, sent date & time, status Awaiting / Positive / No growth / Contaminant, organism, result date). Typing an organism sets the status. Awaiting cultures show on the work plan and in R – Pending. Old culture boxes are carried over.
- Antibiotics: start date **and time**, plus an automatic **Antibiotic log** (start, dose change, stop).
- Neuro: Head US is now a large **Bedside cranial US** box.
- Plan for this shift: the time box suggests Now, STAT, With the round, Before handover and every hour (typing "Now" fills the current time).
- Work plan: each baby card uses the full page width; **Print work plan** button.
- SBAR rewritten: each measure has its centile next to it (e.g. BW 1130 g (5th centile)); only filled data appear; "changes today" from the logs; R has a Pending line (awaiting cultures, consults, imaging reports, next ROP exam).

## Update 14 (sw v25)
- Inotropes, one row per drug: Drug → Started (date & time) → Dose with mcg/kg/min beside the number → Change / DC time → New dose → Change → DC. Leave the time blank to use the current time.
- Each drug's "changes / DC" text sits on its own full-width line under the row. Editing the start time also moves the "started" entry in the log and in that text.
- Inotrope day count and the handover use the start time (e.g. Dopamine 8 mcg/kg/min (D1, from 19/10 08:30)).

## Update 15 (sw v30)
- Top bar: the Day / Night / 24 h shift box is removed.
- All times use one format on every device: **12-hour with AM / PM**. Each time box is typed as h:mm with an AM/PM picker next to it (e.g. 930 → 9:30; type "n" for now; typing 21:30 is also accepted and sets PM). Logs, SBAR, work plan and print show times as e.g. 9:30 PM. Time of birth is one box + AM/PM.
- Blood gases: the date box is day/month only (dd/mm), no year.
- Cardiovascular: **Blood pressure readings** list – add as many readings as needed (date & time, SBP, DBP, mean worked out if blank) with an **Action taken** box for each. Old SBP/DBP/mean become the first reading.
- PDA course: the separate "Course (days)" box is removed; one **Course day** box counts the days from the start date.
- SBAR rewritten as bullets: one bullet per category with sub-points, essentials only (S: baby, severity, problems; B: birth, diagnosis, key antenatal, admission; A: each system with changes from today and yesterday; R: to do, pending, if/then, parents).
- Work plan: each category is a bullet list – Dx, Problems, Resp, CVS, Fluids, Renal/Abd, Infection, Other meds… Changes from today and yesterday are marked ↻.

## Update 16 (sw v31)
- Work plan card, in this order: Born (date & time of birth, PND), Admitted (date, time, from), Age, Weight, Dx, Problems,
  Resp (support, **last BGA only** – cord/admission gases not shown, last ventilation change), CVS (**last BP** + action, inotropes, PDA, last inotrope change),
  Fluids (total intake, IVF, feeding status, UOP, balance, blood sugar, last fluid change), Abdomen (only if a concern),
  Neuro (seizures, anticonvulsants, abnormal exam, cranial US, Sarnat / Thompson score, cooling, aEEG / NIRS, ROP),
  Infection (sepsis status, antibiotics with day, cultures, last antibiotic change), Jaundice (if relevant), Last labs, Imaging (abnormal),
  Transfusions (if any), Lines with days in place, all current Medications with day count, Consults, If / then, Parents update, then the tasks for this shift.

## Update 17 (sw v33)
- Spell check: free-text boxes (notes, plans, details, indications) use the device spell check – misspelt words are underlined and tapping them shows suggestions. It is switched off for name, ID, times, dates, lab cells and drug / organism boxes (those have their own suggestions).
- Maternal antibiotic courses: type any antibiotic; suggestions appear as you type (penicillins, cephalosporins, macrolides, aminoglycosides, carbapenems, etc.).
- Respiratory: **POCUS lung ultrasound score** table just before Respiratory notes – 6 zones (upper anterior, lower anterior, lateral, each side) scored 0–3, total 0–18 worked out automatically; one column per scan (+ New score). "How to score" box (Brat 2015). The latest score goes to the handover and work plan.
- Blood pressure readings: date is day/month only with the time, so it takes less space; SBP / DBP / mean boxes are larger with large numbers.
- Inotropes: start date is day/month only (no year).
- Drug logs (antibiotic and inotrope): one line per event – "Ampicillin 100 mg/kg/dose q8h started", "Ampicillin 150 mg/kg/dose q8h" (new dose), "Ampicillin stopped (day 3)". A dose typed soon after starting completes the "started" line; changing the start time moves that line instead of adding a new one.
- Transfusions: the number (#1, #2…) sits in its own box beside the product; "Received so far" shows the count in a box beside each product.

## Update 18 (sw v40)
- Jaundice: new **Threshold guideline** box – **AAP 2022** (default), **NICE CG98** or **Type levels by hand**. The phototherapy and exchange levels are now filled in automatically from the two Excel files:
  - AAP 2022 (Suppl. Tables 1–4, µmol/L): read by completed hour of age at the TSB (1–336 h) and GA 35–≥40 wk. A **Neurotoxicity risk factor** box (no / ≥ 1, risk factors other than GA) picks the table. Also shows the escalation-of-care level (exchange − 34 µmol/L). Below 35 wk it asks you to choose NICE.
  - NICE CG98 threshold graphs: ≥ 38 wk from the 6-hourly NICE table; 23–37 wk from the NICE graph formula (phototherapy 40 → GA×10 − 100, exchange 80 → GA×10 by 72 h, then flat).
  - Age in hours = TSB date / time minus date & time of birth (now if the TSB time is blank).
- New **TSB vs phototherapy level** box; TSB vs exchange and the BIND-M trigger (within 30 µmol/L) use the guideline levels.
- Handover / work plan show the level with its source, e.g. "photo level 282 (AAP 2022 · 38 wk · no risk factor, 52 h)".
- Babies who already had levels typed in stay on "Type levels by hand" until you change the guideline.
- "Threshold sources & AAP risk factors" reference box at the end of the Jaundice section.

## Update 19 (sw v41)
- New section **Newborn screening & metabolic** (after Neuro, before Investigations):
  - **Newborn blood spot screening**: 1st sample date & time, feeding at sampling (milk / TPN / NPO), automatic **age at sample** with warnings (taken before 24 h; transfusion given before the sample; on TPN; not on milk feeds). Result (awaiting / normal / abnormal – recall / repeat needed / inadequate), abnormal condition with suggestions (CH, CAH, PKU, MSUD, MCAD, galactosaemia, biotinidase, CF, haemoglobinopathy, G6PD, SCID, SMA…), repeat due date, repeat taken, repeat result.
  - **Other screening**: hearing screen (result, OAE / AABR, date), CCHD pulse oximetry (result, pre / post-ductal SpO2), thyroid (TSH / FT4).
  - **Metabolic**: metabolic concern; when chosen – working diagnosis (suggestions), ammonia (automatic check: > 100 high, ≥ 200 urgent metabolic advice), lactate, urine ketones, hypoglycaemia critical sample, tests sent & results, management.
- Work plan: **Screening** and **Metabolic** lines (flagged for abnormal NBS, hearing refer, CCHD fail, ammonia > 100).
- SBAR: Screening and Metabolic in Assessment; Pending lists NBS sample not taken, NBS / repeat result awaited, repeat due date, hearing screen not done / booked, critical sample results.

## Update 20 (sw v42)
- **Print fix for phones.** Some phones (especially the app installed on the iPhone home screen) ignore the Print button. Print / PDF and Print work plan now check whether the print screen opened; if not, a box appears with **Share / save print file**: it makes the same A4 print layout as a file (Save to Files, WhatsApp, AirDrop, email). Open the file → Share → Print (on iPhone, pinch out on the print preview to save as PDF). "Try Print again" and step-by-step help are in the same box.
- Where printing works (computer, Safari / Chrome tab) nothing changes – the print screen opens as before.
- Baby print: the jaundice guideline box only prints when a TSB is entered.

## Update 21 (sw v43) – checked against the paper follow-up sheet
- Respiratory: new mode **SiPAP / BiPAP** (P high, P low, rate, T high, FiO2). New **CXR** box (date, findings, tube / line tips) – shown in the work plan (if not normal) and the SBAR.
- Blood investigations: new **Cardiac** group – **BNP / NT-proBNP** and Troponin (dated like the other labs).
- Everything else on the paper sheet was already in the app (maternal labs, HVS, urine, CTG, cord / admission gases, Apgar, CGA, current weight, TPN / dextrose, renal labs, liver & bone, coagulation, TG, blood group / DCT / G6PD, head US, imaging, medications, plan).

## Update 22 (sw v44)
- Cardiovascular: **Targeted neonatal echo (TnECHO) forms** from the unit forms – each is a table with one column per exam (+ New exam), so follow-up exams sit side by side:
  - **Hypotension / haemodynamic assessment**: structures, preload (filling, LVEDD, IVC), LV systolic (contractility, EF M-mode, FS, EF Simpson, mVCFc, SVI, MPI), diastolic (E/A, E/E′), s′, RV (TAPSE, FAC), afterload (SVR, wall stress), LVO / RVO, catheter position, pericardial effusion, recommendation.
  - **PDA assessment**: diameter (size worked out), CW Doppler pattern, the 6 items of the **PDA shunt volume score** – points worked out automatically from the numbers (total /12) – and **treatment criteria** (diameter > 1.5 mm AND L-R flow AND score ≥ 6).
  - **PPHN assessment**: PFO/ASD and PDA shunt direction, PDA gradient / est. PAP, IVC, TR gradient / est. PAP, PAAT/RVET, IVS configuration, RV function (eyeballing, TAPSE, FAC, MPI, RVO), LV function, recommendation.
  - Normal ranges from the forms under each label; values outside them turn red. Latest exam of each form goes to the work plan and SBAR (abnormal items + recommendation).
- **OI / OSI** (Blood gases table, Respiratory): the FiO₂, MAP, SpO₂, OI and OSI rows now also show when the baby is on invasive ventilation / HFOV or has a PPHN echo exam (as well as PPHN in diagnosis / problems / echo). A new gas column takes FiO₂ and MAP from the current ventilator settings. OI uses arterial pO₂; OSI uses SpO₂. Last BGA on the work plan shows OI (with severity band) and OSI.

## Update 23 (sw v45)
- Blood gases: **OI is worked out only for arterial gases** (site = Art; needs FiO₂, MAP, pO₂) and **OSI only for capillary / venous gases** (needs FiO₂, MAP, SpO₂). A new **"Oxygenation index / saturation index (latest gas)"** box under the gas table shows the latest value, with OI severity band, gas time, FiO₂ and MAP.
- Echo forms: a box under each form shows what is worked out automatically for the latest exam – PDA: **size, shunt score /12, treatment criteria**; hypotension and PPHN forms: values outside the normal range and abnormal findings.
- Everything the app calculates inside tables (OI / OSI, PDA size / score / criteria, Thompson, Sarnat, lung US totals) and the new automatic boxes now have their own **purple colour**, so they stand apart from boxes you type in.

## Update 24 (sw v46)
- OI / OSI: removed the formula and "needs …" notes. Rows are labelled just OI and OSI; the "OI / OSI (latest gas)" box under the gas table appears only once a value has been calculated.

## Update 25 (sw v47)
- OI and OSI values are shown in their own blue box (in the gas table and in the "OI / OSI (latest gas)" box); the box turns **red when the value is above 15**.
- The OI comment (moderate 15–25 · severe 25–40 · very severe > 40) appears only when OI is above 15 – in the latest-gas box and on the work plan.

## Update 26 (sw v48)
- Date & time boxes: the date part is wider; time (h:mm) and AM / PM stay as two small boxes beside it.
- Blood pressure readings: removed the "Normal range needs DOB, time of birth and GA" note.
- PDA echo: PDA size and shunt score show as coloured boxes in the table and in the summary box (size: small green · moderate amber · large red; score ≥ 6 red with "high shunt"; treatment criteria red when met). Criteria are only judged once all 6 score items are in, or the score already reaches 6.
- Feeds: choosing **Other** opens an "Other feed / special formula" box with suggestions (hydrolysed, amino-acid, MCT, lactose-free, soy, AR, high-energy, renal, PKU / MSUD / urea-cycle / organic-acidaemia formulas, ketogenic…) – or type your own. It shows in the work plan and handover.
- Cultures: the Status box is removed to give more room. Status now follows the Organism box (blank / "Awaiting result" = awaiting; "No growth"; "Contaminant"; any organism = positive).
- Newborn blood spot screening is now a list – **+ Screening sample** adds as many as needed (sample type, date & time taken, status, and a **Result** box to write the result or pick a condition). "Feeding at 1st sample", age at 1st sample and "Next sample due" stay. Old 1st / repeat entries are moved into the list automatically.
- Metabolic: **Special investigations (metabolic team)** list – investigation name (with suggestions: amino acids, organic acids, acylcarnitines, carnitine, ammonia, lactate / pyruvate, ketones, insulin / cortisol / GH, reducing substances, orotic acid, succinylacetone, homocysteine, GALT, biotinidase, VLCFA, CDG, CSF glycine / lactate, AASA, sulphite, copper, 7-DHC, lysosomal enzymes, GAGs, genetics…), date and result. Investigations without a result appear under Pending. The old "tests sent" text is moved into the list.

## Update 27 (sw v49) – fixes found with a 5-day test baby
- Test file **NICU-test-baby-5-days.json** (tap ⇩ Receive and pick it): term baby with HIE (cooling), MAS, PPHN on HFOV / iNO, inotropes, seizures, EOS work-up, transfusions, TPN, jaundice, newborn screening and metabolic tests, 21–25 Oct 2026. Delete it when done (Status & handover → Delete this baby).
- "OI / OSI (latest gas)" box now uses only the most recent gas (it was showing an older value when today's gas had no MAP).
- Feeds → Other: new **kcal / 100 ml** and **carbs g / 100 ml** boxes, so calories and glucose from special formulas are worked out.
- Newborn screening: sampling warnings (before 24 h, after transfusion, on TPN) stop once a repeat sample has been taken.
- No doubled words in handover lines (e.g. "Normal – Normal …", "contaminant Contaminant").
- Echo forms fold away once they have exams (tap to open); the coloured summary box stays visible. Shorter Cardiovascular section.
- Print: calculated rows (OI / OSI, Thompson / lung US totals, PDA size / score) were missing – now printed; BP normal-range boxes, normal-range notes, change-log dates and medication rows no longer print oversized (the test baby prints on 4 pages instead of 5).

## Update 28 (sw v50) – easier to read
- Numbers and dates in boxes are **bold**; dates (date of birth, cultures, all date boxes) are centred.
- Location (e.g. **C3 S1 ISO 1**) is shown in **red bold** on the baby tab, at the top of the baby file, on the work plan cards and the SBAR header.
- Text boxes grow automatically to show everything written (Diagnosis, Current problems, notes, indications, CXR, consult / imaging notes, metabolic results, echo recommendations…). CXR is now a large box.
- Blood gases: the date spans the whole column above time and AM / PM; a line separates each gas.
- Sarnat and Thompson tables: wider pick-lists so the whole choice can be read (narrower label column on phones).
- Thyroid (TSH / FT4) removed from Newborn screening.
- SBAR card: each category name on the left, its items as separate small boxes, numbers in bold, changes marked ↻. Copied text is unchanged.

## Update 29 (sw v51)
- Text boxes are only as tall as what is written in them (one line when short or empty) and grow line by line as you type – no more oversized boxes. They re-measure when the screen is rotated or resized.
- The section bar (1 Patient … 19 Status & handover) stays at the top while scrolling, under the top bar – tap any section to jump there.
- Floor, Station and Bed boxes show the location in **red bold**.
- Date boxes: date centred left–right and top–bottom.
- SBAR card: less empty space (narrower name column, tighter rows). The "Full text to copy" box stays a fixed size with its own scroll.
- Antenatal antibiotic course details box grows to show the whole text.

## Update 30 (sw v52)
- Tables (blood gases, labs, echo forms, Sarnat, Thompson…): every box and its value is centred in its column; dates centred. Number boxes everywhere show the number in the centre (no up/down arrows).
- Boxes with suggestions (other feed / special formula, DCC reason, gastric aspirate colour, organism, newborn screening sample / result, metabolic investigations, plan time…) now grow to show the full text. Suggestions still appear: tap an empty box to see the whole list, or type to filter (matches any part of the name).
- Task, previous-medication and antenatal antibiotic boxes also grow with their text.
- Fixed overlapping boxes in Lines & tubes and Transfusions (date / time / AM-PM / days no longer run into each other on any screen size).
- HIE & cooling rebuilt, in this order: **Open HIE Calculator – CPQCC Cool Tool (California)** (opens https://cpqcc.org/cooltool/, needs internet) → Sarnat and Thompson (from the tables only; the manual boxes were removed) → Cooling status → **Cooling started** + **Age at start of cooling** (automatic from date & time of birth) → **Cooling method** + **Target temperature** → **Temperature changes** list (+ Temperature change: time, new temperature, reason) → Cooling hour (while cooling) → **Cooling ended** + **Cooling duration** (automatic) → current core temp, aEEG, NIRS, MRI. The old "method / target" choice is split automatically into method + target temperature.
- SBAR card: larger text; on phones each category name sits above its items.

## Update 31 (sw v53)
- Removed the outside HIE calculator link.
- New **Cooling eligibility check – AAP 2014 (NICHD trial criteria)** inside Neuro (shown for GA ≥ 35 wk or HIE; opens automatically until cooling has started). Works offline, no outside links.
  - **A · Gestation & age**: GA ≥ 36 wk and ≤ 6 h at assessment (assessment time box; blank = now). 35 wk → "discuss"; > 6 h → "discuss – late cooling"; BW < 1800 g flagged.
  - **B · Evidence of asphyxia**: worst pH / BE in the 1st hour taken automatically from the cord, admission (if ≤ 1 h) and gas tables, or typed here. pH ≤ 7.0 or BE ≤ −16 = met; pH 7.01–7.15, BE −10 to −15.9 or no gas → needs an acute perinatal event plus Apgar ≤ 5 at 10 min (from Birth) or assisted ventilation ≥ 10 min.
  - **C · Encephalopathy**: clinical seizures (or Seizures = Confirmed in Neuro), or ≥ 3 of the 6 NICHD categories moderate / severe (consciousness, spontaneous activity, posture, tone, primitive reflexes, autonomic).
  - Result: MEETS / does NOT meet / incomplete (lists what is missing). Shown in the handover. Decision support only.

## Update 32 (sw v54)
- Cooling eligibility check updated to the **AAP clinical report 2026** (Zanelli et al., *Pediatrics* 2026;157(2):e2025073627), which replaces the 2014 statement: ≥ 36 0/7 wk, moderate–severe HIE, start within 6 h, 33.5–34.5 °C for 72 h.
  - 35 wk now reads "outside AAP 2026 criteria – discuss" (was "many units cool from 35 wk").
  - Mild-only exam: "AAP 2026: cooling not recommended for mild HIE".
  - Target temperature outside 33.5–34.5 °C turns red; a cooling duration under 72 h is flagged.
  - Blood gas / Apgar / ventilation / 6-category exam rules unchanged (NICHD trial criteria, as used by the report's eligibility).

## Update 33 (sw v55) – new section order
1 Patient · 2 Antenatal history · 3 Birth · 4 Respiratory · 5 Cardiovascular · 6 Fluids & nutrition · 7 Abdomen & renal · 8 Neuro · 9 Infection · 10 Lines & tubes · 11 Current medications · 12 Previous medications · 13 Jaundice · 14 Investigations · 15 Transfusions · 16 Newborn screening, ROP & metabolic · 17 Consultations · 18 Plan for this shift · 19 Status & handover.
- ROP screening moved from Neuro to section 16, before the newborn blood spot screening (data and ROP log unchanged).
- Transfusion "Unit" box widened on medium screens.

## Update 34 (sw v56) – full review: safety fixes, new fields, new layout
Safety
- **Shift date** now starts on today at every launch and rolls over at midnight. Picking another date is deliberate back-dating and shows an amber banner with **Back to today**. (Before, an old date stayed set and silently changed log dates and every Day count.)
- **Blood gas unit**: pCO₂ / pO₂ are in **kPa** (unit default); mmHg can be chosen in Handover → Sync & settings. OI converts kPa × 7.50062. (Before, the app guessed: any pO₂ < 30 was treated as kPa, so a real PaO₂ of 25 mmHg gave OI ≈ 5 instead of ≈ 38, and a pO₂ ≥ 30 kPa was treated as mmHg.)
- **Saving**: if the device storage is full or blocked a red **Not saved** banner appears (before: silent failure). Saving is grouped (350 ms) and only edited babies are compared – faster with many babies.
- **Backup**: asks the browser for persistent storage; shows the last backup date and reminds after 3 days without a backup.
Clinical content
- Apgar 10 / 15 / 20 min open when the 5-min Apgar is **< 7** (NRP / AAP–ACOG).
- "Corrected age" renamed **CGA / PMA**; Thompson total 0 reads "normal".
- Cooling check wording updated to AAP 2026: started at 6–24 h → small benefit, "discuss"; > 24 h not eligible; 35 wk → select cases with the family.
- New fields: consanguinity; pregnancy (twins / triplets, birth order, chorionicity); maternal GBS, HIV, HBsAg, syphilis, rubella, HCV, antibody screen; admission temperature (WHO categories); vitamin K, Hep B, BCG; **iNO** (status, ppm, start – logged); NEC modified Bell stage; size / length / tip for every line and tube (ETT size and cm at lip).
- Lab rows show units (SI). **CCHD pulse oximetry** algorithm (right hand + foot → pass / repeat / fail, AAP 2020).
- Linked data: latest Imaging X-ray shown under CXR; latest lab-table TSB shown in Jaundice with **Use this**.
- Ranitidine removed from drug suggestions. BIND-M unchanged (unit uses BIND-M).
Layout and usability
- Each baby has a **summary strip** (location, name, ID, severity, GA, PND, CGA / PMA, weight, support, required boxes still empty) and **five tabs**: Today · Results (blood gases, echo forms, labs, transfusions, screening) · Background (patient, antenatal, birth) · History (all change logs, previous meds, consults) · Handover (SBAR, sync & settings).
- Each system shows its **last change** under the title; the full logs are in History.
- Required boxes marked *; implausible values get a red box and a short message (e.g. FiO₂ entered as 0.6).
- Deleted rows and log entries can be restored with **Undo** (7 s).
- One consolidated stylesheet (150 → 22 `!important`); colour has one meaning: white = typed, teal = calculated, red = out of range. Location is no longer red.
- Pinch-zoom allowed; time / date boxes carry their field name for screen readers.
Sync and security
- Same baby changed on two devices → the older version is kept as a **conflict copy** (nothing lost).
- Files that are not password-locked ask before opening; ids / locations from files are checked before use.
- New sync files use 600,000 PBKDF2 rounds (older files still open). Print-file fallback warns that it is not locked.
- Service worker: on slow Wi-Fi the saved copy opens after 3 s.
Upload `index.html`, `sw.js` (v56), `manifest.webmanifest` and this README. Saved babies open as before.

### Upload checklist (v58)
1. Upload `index.html`, `sw.js`, `manifest.webmanifest` and `README-v2.md` to the repository root (replace the old ones). Icons are inside the files – nothing else is needed. `refdata.js` and `tools/` are no longer used and can be deleted.
2. After GitHub Pages updates (1–2 min), open the app once while online, then close and reopen it so the new version (sw v58) is used.
3. Blood gases are in **kPa** by default. Check Handover → Sync & settings shows "kPa".
4. Send a backup (⇪ Send) from each device after updating – the new version reminds you every 3 days.
5. Optional: `NICU-demo.html` is a stand-alone example with a test baby; it uses separate storage. Do not upload it to the live site unless you want it public.

## Update 35 (sw v57) – more colour, same meaning
- Each body system has its own colour: section header, number chip, sub-headings, section bar chips and work-plan labels (respiratory blue, cardiovascular berry, fluids cyan, abdomen orange, neuro violet, infection olive, jaundice gold, lines slate, medicines green, plan indigo, antenatal pink, birth amber; results tab follows the same system colours).
- Summary and work-plan tiles are colour-coded (GA, PND, CGA / PMA, weight, support); SBAR blocks are tinted S amber · B blue · A teal · R red.
- Status colours are unchanged and reserved: white box = typed, teal tint = calculated, red = out of range / act, amber = warning. Dark mode and print follow the same colours.

## Update 36 (sw v58) – clearer automatic boxes, iNO only when relevant
- **iNO** section shows only when it applies: PPHN in Diagnosis / Current problems / echo, "hypoxaemic respiratory failure" (or HRF) written in Diagnosis / Current problems, latest OI > 15, or iNO currently On / Weaning.
- **Latest blood gas** (Respiratory) shows each value in its own box with units: pH, pCO₂, pO₂ (kPa), HCO₃, BE, lactate, FiO₂, MAP, SpO₂, and OI / OSI (red when OI > 15).
- **Automatic summaries are bullet lists**: latest TnECHO (one heading per exam, findings as bullets, recommendation in bold), PDA / haemodynamic / PPHN summaries, cooling-check A / B / C details, phototherapy / escalation / exchange levels shown as boxes with the guideline details as bullets.

## Update 37 (sw v59) – Today weight, simpler maternal screen, folding old data
- **New Today section "Weight & growth"** (first in Today): current weight, length, head circ. and **one** *Measured on* date on one row, then growth notes. The date fills in with the shift date when you type; change it to enter yesterday's values. A **Weight change** box shows the previous weight and the change in bold (e.g. Previous 1240 g on 26/10 → +25 g; g/day if more than 1 day apart), and warns when the measurement is 2 or more days old. The weight tile shows the date when it is not today.
- Patient: "Change from BW" box removed; birth measurements on one row; current measurements shown on one line (Weight · Length · HC, date, Edit).
- **Maternal investigations**: blood group, antibody screen, **HVS (GBS)** (one box; "Other organism grown" opens a details box), HIV, HBsAg, syphilis. **Extra screening** (Illegal baby, Mother addicted, Unbooked, Other) shows Rubella and Hepatitis C, and **+ Extra investigation** rows (name with suggestions + result). Tests without a result appear under Pending.
- Vitamin K and BCG removed. **Hepatitis B vaccine and HBIG** (with time given) appear only when the mother is HBsAg positive; not given yet → Pending.
- Respiratory: mode and all ventilator settings on **one line**.
- Antibiotics / medicines: only the **dose to give** is shown (e.g. 125 mg / dose) in a teal box, with the weight used. No mg/kg/day conversions.
- **Surfactant** given on an earlier day folds into one line (doses, last dose, PND) with **Show / add dose**. Work plan shows surfactant only on the day given and the next day.
- **Blood pressure**: readings from earlier days fold under "Earlier readings"; each reading shows the normal range for its own date (GA, PND and CGA), so a reading entered today gets today's range.
- **Antenatal steroids**: new option **Multiple courses** opens Course 1 and Course 2 (rescue), each with status (complete / incomplete), date and steroid. Shown in the handover.
- Text in all boxes is **bold** (placeholders stay light).
- Bed tabs at the top show the baby as **B/O + first name + first letter of the 2nd name** (e.g. "Baby of Sara Ahmed" → B/O Sara A.) instead of the task count.

## Update 38 (sw v60) – cleaner Today page
1. Empty score tables (lung ultrasound, Sarnat, Thompson) show only the "+ New score" button until the first score.
2. Inotropes: only Drug 1 shows; the next row appears when the one before it is filled.
3. Short boxes share a row: PDA + size + course; urine output + losses; seizures moved into the neuro examination. Rows whose boxes are all hidden leave no gap.
4. Section chips get an amber dot when something in that section changed today.
5. Daily values typed on an earlier day (blood glucose, urine output, gastric aspirate, girth, vomiting, stool, abdomen, AXR, TSB, CXR, core temp) turn amber with "yesterday" / "n d old". Works for values typed after this update.
6. **Open tasks** strip at the top of Today with tick boxes (ticks the task in Plan for this shift too).
7. Section chips use short names (Resp, CVS, Meds…) and wrap onto two lines instead of scrolling sideways.

## Update 39 (sw v61) – timed changes, OI/OSI always, TPN by GIR, Numeta, loss replacement, TOP thresholds
1. **Time of change** bar at the top of Resp, CVS, Fluids, Abdomen, Neuro, Infection and Jaundice (Today). Set the time (dd/mm + h:mm AM/PM) and every change made in that section is logged at that time in History → Change logs. Set it before or straight after the changes (changes from the last 15 min move to the chosen time). Stays on for 15 min, then goes back to "now". A time later than now just after midnight is taken as yesterday.
2. New logs: **Abdomen & renal** (abdomen, NEC, vomiting, losses, replacement), **Neuro** (seizures, anticonvulsants, cooling, aEEG), **Jaundice** (TSB, phototherapy); caffeine and surfactant changes go into the ventilation log. Changes also appear in the handover and work plan.
3. **OI / OSI** rows are always in the gas table. A new gas takes FiO₂ and MAP from the current settings (HFOV MAP; CPAP level; conventional / NIPPV / BiPAP estimated) – type over with the ventilator's MAP if different. If OI / OSI cannot be worked out, the box says what is missing.
4. Today → Resp shows the **last 2 gases** with ↑ ↓ against the gas before (also in the work plan and handover).
5. Lung ultrasound, Sarnat and Thompson: only a "+" button until the first score (no "how to score" box until then). CVS: **+ Inotropes, + PDA, + Echo** buttons – the boxes appear when pressed or when they hold data (opened but left empty, they fold again the next day).
6. Fluids: **Glucose ordered as GIR** → dextrose % needed (with a "Use" button; warns > 12.5 % = central line). For TPN the dextrose is worked out in the volume without the lipid. **Lipid type** box (SMOFlipid, Intralipid, ClinOleic, Lipofundin, Omegaven) with lipid volume ml/kg/d and ml/h. New fluid types **Numeta G13%E (preterm)** and **Numeta G16%E** (3- or 2-chamber bag, volume) → GIR, protein, lipid, kcal, Na, K, Ca, PO₄ from the Baxter SmPC, with max volume / rate warnings.
7. Abdomen: **GI loss replacement** for stoma, NG/OG and gastric aspirate losses: ml/kg/day, red when > 20, replacement split q6h / q8h / q12h (100 / 75 / 50 %), replacement fluid.
8. Cultures: **Swab from** box (stoma, eye, nose, ear, umbilical, rectal… or type). The culture list is the same in Today → Infection and Results → Investigations; old C/S and Swabs lab-table cells were moved into it.
9. Medicines: **Route** box next to the dose (filled in for common drugs). **Budesonide (Pulmicort)** and Salbutamol (nebulised) added. Caffeine has a route box.
10. **Diagnosis & problems** is now the first Today section – the same boxes as in Patient, so editing either updates everywhere.
11. Transfusions: **PRBC threshold – TOP trial lower arm** (Hb g/L: week 1 110 / 100, week 2 100 / 85, week ≥ 3 85 / 70, with / without respiratory support) compared with the latest Hb; flagged in the work plan when below. Preterm babies only.
12. Lab table: normal ranges under each test; values outside them turn **red** (Hb uses the TOP threshold for preterm babies). Ranges are typical neonatal values – edit INV_ROWS in index.html to match your lab. Abnormal values show ↑ ↓ in the work plan.
Upload `index.html`, `sw.js` (v61), `manifest.webmanifest` and this README.
Test file **NICU-test-baby-5-days.json** (v61 – v62): open it with ⇩ Receive (answer OK to "not password-locked"). 27+3 wk ELBW boy, 980 g, born 24/10/2026 – RDS on SIMV, hsPDA on paracetamol, dopamine, SIP with ileostomy (stoma losses replaced q6h), TPN ordered by GIR with SMOFlipid, CoNS in blood culture, stoma / nose / rectal swabs, Hb below the TOP threshold, abnormal labs in red, logs for every system. Delete it after testing (Handover → Delete this baby). Do not upload it to the live site.

## Update 40 (sw v62) – automatic growth centiles
- Centiles are worked out automatically from the growth charts you sent (no more typed centile boxes):
  - **Born ≤ 36+6 wk: Fenton 2013** (girls / boys; weight, length, head circ.) by PMA up to 50 weeks (from v63: read at the exact day, see Update 41). The centile is placed between the 3rd, 10th, 50th, 90th and 97th curves; below / above the outer curves it shows "< 3rd" / "> 97th".
  - From **50 wk PMA**: WHO by corrected age (PMA − 40 wk).
  - **Born ≥ 37+0 wk: WHO Child Growth Standards** by actual age (L, M, S by month to 24 months). WHO head circumference was not in the WHO file, so the official WHO L, M, S head-circumference table (CDC data tables for the WHO charts) was added.
- Patient → **Birth centiles** box (weight, length, head circ.) with **SGA / AGA / LGA** (< 10th / 10th–90th / > 90th). Centiles typed in older versions are listed under it.
- Today → Weight & growth → **Centiles** box for the current weight, length and head circ. on their "Measured on" date, the change in weight z-score since birth (↓ = falling across centiles), and the previous weight's centile. Values < 10th or > 90th are red.
- Centiles are added to the work plan (BW, CW) and the handover (birth and current measurements). Needs sex (M / F), GA and date of birth.
- The Fenton values are digitised from the chart (≈ ± 10–20 g); for a borderline result check on the official chart.

## Update 41 (sw v63) – new Fenton table (day by day)
- Fenton 2013 data replaced with the new workbook: one row per day, weight 22+0 to 50+0 wk, length and head circ. 23+0 to 50+0 wk, all five centiles (3rd, 10th, 50th, 90th, 97th) to 50+0 (the old table had no length 90th / 97th near 50 wk).
- Centiles are read at the **exact PMA** (e.g. 30+1), the same way PediTools does – no more mid-week reading. The workbook was checked against PediTools within about 1 centile; confirm borderline values (e.g. right at the 10th) in PediTools or on the chart.
- After 50+0 wk PMA: WHO by corrected age, as before. Born ≥ 37+0 wk: WHO, unchanged.
- Test file **NICU-Fenton-examples.json** (⇩ Receive): 3 boys and 3 girls (C4 S2 beds 1–6) to compare with PediTools. Delete them after checking.

## Update 42 (sw v64) – Fenton centiles checked against PediTools
- For every day of the Fenton table the app now fits smooth curve parameters (L, M, S – the method PediTools uses). These reproduce the 3rd–97th curves of the table within 0.5 %.
- Checked on 6 babies (3 boys, 3 girls; 18 measurements) against PediTools Fenton 2013: within 0.06 z everywhere (largest difference 2.1 centiles: boy 35+4 HC 33.5 cm → app 75.8 %, PediTools 77.9 %), 16 of 18 within 0.6 centile.
- Results are shown as PediTools shows them: centile, % with one decimal and z with two decimals (e.g. 7.7 % · z −1.43). Values below the 3rd or above the 97th now get an exact centile (e.g. 1.2 %) instead of "< 3rd".
- WHO (born ≥ 37 wk) unchanged.

## Update 43 (sw v65) – Fenton calibrated to PediTools, no z-scores
- Fenton curves corrected with 16 PediTools Fenton 2013 results (your screenshots: boys 23+4 to 35+4, girls 23+2 to 36+6; 48 measurements). At those ages the app now matches PediTools within 0.1 centile; between them about 0.4 centile on average (boys' head circ. 32–37 wk up to ≈ 2.5). The correction fades out 4 weeks after the last checked age.
- z-scores removed from the screen: only the centile and % (e.g. 8th · 7.7 %). The change since birth is shown as "↓ from 45th at birth".
- New workbook **Fenton_2013_Preterm_Growth_Charts_calibrated.xlsx**: the corrected day-by-day centiles with L, M, S for every day, and a 'PediTools check' sheet that recalculates every screenshot value by formula.

## Update 44 (sw v66) – tab order, history by system
- Tabs from the left: **Background · History · Results · Today · Handover** (the file still opens on Today).
- History is now **system by system**, in the same order and colours as Today: Resp, CVS, Fluids, Abdomen, Neuro, Infection, Lines, Previous meds, Jaundice, ROP, Consults – each with its own chip, oldest change first, + Entry to add one by hand.
- "All changes" under a Today section opens that system's history directly.

## Update 45 (sw v67) – Diagnostics tab, ROP in Today
- The Results tab is now **Diagnostics**, in this order: 1 Blood gases · 2 Labs (blood group / DCT / G6PD, cultures & swabs, lab table) · 3 Imaging (its own section) · 4 TnECHO · 5 Transfusions · 6 Newborn screening (newborn blood spot screening, metabolic, other screening – hearing and CCHD – then notes).
- **ROP screening** moved to Today (after Jaundice), with its own "Time of these changes" bar; the ROP log stays in History → ROP. Saved data unchanged.

## Update 46 (sw v68) – bed numbering
- **C6 and C7**: rooms are numbered across the floor – S1 rooms 1–3, S2 rooms 4–6, S3 rooms 7–9 (4 beds each), plus isolation rooms 1 and 2 in each station.
- **C3 and C4**: S1 unchanged (ISO 1–4, beds 1–9); **S2 continues the numbering from bed 10** (beds 10–24).
- Babies already saved move to the new numbers automatically, once (e.g. C3 S2 bed 3 → bed 12; C6 S2 room 1 → room 4; C7 S3 room 3 → room 9). Files received from a device that has not been updated are converted the same way.

## Update 47 (sw v69) – lab ranges from your reference files
- Lab table ranges now come from **Pediatric_Lab_Reference_Ranges.xlsx** (CURRENT Dx & Tx Pediatrics 27e 2025, Pediatric Reference Intervals 8e 2021, Gomella 8e) and **Coagulation_Reference_Ranges.xlsx**, by age in days (and sex where the book gives separate ranges). Each column is checked against the range for the baby's age on that date; "N:" under each test shows today's range.
- Set as you asked: **DSB ≤ 17.1 µmol/L**, **CRP < 6 mg/L**, **nRBCs < 8 /100 WBC**, **fibrinogen in g/L** (Gomella: term or preterm, day 1 / 5 / 30).
- PT and APTT (Gomella, term vs preterm) and creatinine, PCT and D-dimer flag only when high. Hb: preterm babies keep the TOP transfusion threshold as the lower limit. INR is not in the files: preterm ≤ 1.85 (healthy preterm, coagulation file), term ≤ 1.5. BNP / NT-proBNP and troponin are not flagged (assay-dependent).
- Blood gases: the unit / OI note and the "OI / OSI (latest gas)" box were removed (OI and OSI still show in the gas table and in Today).

## Update 48 (sw v70) – centile boxes
- Centile boxes no longer repeat the PMA / age (it is already shown at the top of the file): e.g. "Birth weight 980 g · Fenton 2013 – 45th 45.3 %".
- Patient → **Current measurements** now uses the same boxes as the birth centiles (weight, length, head circ. with chart and centile, measured-on date, Edit).

## Update 49 (sw v71) – lab ranges from published neonatal references
Replaces the ranges of Update 47. Each column is checked for the baby's age on that date.
| Test | Normal / red when | Source |
|---|---|---|
| TLC ×10⁹/L | day 1: 5–30; from day 2: 5–21 | Rodwell haematological scoring system, J Pediatr 1988 |
| Hb g/L | term 130–220; preterm: TOP threshold – 220 | Gomella (neonatal anaemia < 130; polycythaemia Hct > 65 %); TOP trial, NEJM 2020 |
| Platelets ×10⁹/L | 150–450 | neonatal thrombocytopenia < 150 |
| nRBC /100 WBC | < 10 | healthy newborns < 10 (gone by day 4) |
| Retics % | day 1: 3–7 | Gomella (cord blood) |
| CRP mg/L | < 10 | Gomella Ch 146 |
| PCT ng/mL | day 1 ≤ 21, day 2 ≤ 15, day 3 ≤ 2, then < 0.5 | Chiesa et al., Clin Infect Dis 1998 (first 48 h) |
| PT, APTT, fibrinogen | term / preterm, day 1 / 5 / 30 (PT, APTT red only when high) | Andrew et al., in Gomella Table 92-1 |
| INR | ≤ 1.85 | healthy preterm newborns, 97.5th centile (coagulation reference file) |
| Na / K mmol/L | 135–145 / 3.5–6.0 | neonatal normal ranges (hyperkalaemia treated > 6.5) |
| Creatinine | red on a rise ≥ 26.5 µmol/L in 48 h or ≥ 1.5 × lowest earlier value, or ≥ 221 | neonatal modified KDIGO AKI criteria |
| Ca mmol/L | term 2.0–2.75; preterm 1.75–2.75 | neonatal hypocalcaemia definitions (Vuralli 2019) |
| DSB µmol/L | ≤ 17.1 | NASPGHAN–ESPGHAN cholestasis guideline 2017 |
| ALP U/L | ≤ 900 (with PO₄ < 1.8 → bone disease) | Backström et al., Acta Paediatr 2000 |
| Triglycerides mmol/L | ≤ 3.0 | ESPGHAN/ESPEN/ESPR/CSPEN PN guidelines: lipids, 2018 |
| Vitamin D nmol/L | ≥ 50 | ESPGHAN / Pediatric Reference Intervals |
| Urea, Mg, PO₄, albumin, ALT, AST, GGT | by age | CURRENT Diagnosis & Treatment Pediatrics 27e (2025), Ch 46 |
| D-dimer, PTH, BNP / NT-proBNP, troponin | not flagged | assay-dependent |

## Update 50 (sw v72) – anion gap, lab table without reference text
- Blood gases: new rows **Na, K, Cl**. When a gas shows **metabolic acidosis** (pH < 7.35 with HCO₃ < 22 or BE < −4) the **anion gap** = Na − (Cl + HCO₃) is worked out in its own box, like OI; red with "high" above 16 mmol/L (normal ≈ 8–16). Without Na or Cl it says "needs Na, Cl". The anion gap row only appears when at least one gas is acidotic, and is not shown for other gases. It also shows in Today's last 2 gases and in the work plan / handover gas line.
- Labs: the reference values ("N: …") under each test were removed. Values outside the ranges of Update 49 still turn red.

## Update 51 (sw v73) – your reference ranges for the red boxes
| Test | Term (≥ 37 wk) | Preterm | Source (as supplied) |
|---|---|---|---|
| Hb g/L | birth 140–220 · day 3 150–210 · day 7 135–215 · day 14 125–205 | low limit = TOP threshold, high limit as term | NHS laboratory reference intervals; TOP trial |
| WBC ×10⁹/L | 10–26 · 7–23 · 6–22 · 6–22 | birth 9–30 · 24 h 9.4–34 · 1 wk 5–21 · 2 wk 5–20 · 1 mo 5–19.5 | NHS; Safer Care Victoria |
| Platelets ×10⁹/L | 100–450 · 210–500 · 160–500 · 170–500 | 150–350 | NHS; Safer Care Victoria |
| Urea mmol/L | 1.0–6.5 | 1.0–6.5 | |
| Na / K mmol/L | 135–145 / 3.5–5.5 | 135–145 / 3.5–6.0 | |
| Mg mmol/L | 0.65–1.05 | 0.65–1.05 | |
| Ca mmol/L | 2.0–2.75 | 1.75–2.65 | |
| Ionised Ca mmol/L (new row) | 1.10–1.40 | 1.10–1.40 | |
| PO₄ mmol/L | 1.4–2.6 | 1.5–2.7 | |
| Albumin g/L | 28–44 | by GA: 27 wk 21–33 · 29 wk 23–34 · 31 wk 22–35 · 33 wk 22–35 · 35 wk 22–36 | |
| ALP U/L | day 0–7 75–300 · 8–28 90–477 · 29–90 90–540 | by GA: 27 wk 35–604 · 29 wk 119–465 · 31 wk 112–450 · 33 wk 110–398 · 35 wk 113–360 | Manchester University NHS FT |
| TSB | red at / above the phototherapy level of the Jaundice guideline (AAP 2022 / NICE CG98 / typed level) for the baby's age on that date | | |
| DSB µmol/L | red > 17.1 | | NASPGHAN–ESPGHAN 2017 |
Age bands: birth = day 1–2, day 3 = 3–5, day 7 = 6–11, day 14 = from day 12 (preterm WBC: birth = day 1, 24 h = day 2–4, 1 wk = day 5–11, 2 wk = day 12–21, 1 month after). Preterm GA rows: < 28 → 27 wk, 28–29 → 29, 30–31 → 31, 32–33 → 33, 34–36 → 35. TSB uses the age at the start of that date (the lowest level that day). Other tests as in Update 49.

## Update 52 (sw v74) – final: no red boxes in lab results
- Lab results are no longer coloured red and the work plan's "Last labs" has no ↑ ↓ arrows. (The reference ranges stay in the code, switched off – `LAB_FLAGS=false` in index.html – so they can be turned back on later.)
- Unchanged: anion gap and OI / OSI in blood gases, the TOP transfusion threshold box, and the Fenton / WHO centiles.

### Files in this version
- **Upload to GitHub (replace the old ones):** `index.html`, `sw.js` (nicu-duty-v74), `manifest.webmanifest`, `README-v2.md`.
- **For testing only – do not upload:** `NICU-test-baby-5-days.json` (⇩ Receive), `NICU-Fenton-examples.json`, `NICU-Fenton-extreme-examples.json`, and the demo pages `NICU-demo-5-days.html`, `NICU-Fenton-examples.html`, `NICU-Fenton-extreme-examples.html`.
- **Reference:** `Fenton_2013_Preterm_Growth_Charts_calibrated.xlsx`.
After uploading, open the app once while online, then close and reopen it so v74 is used. Send a backup (⇪ Send) from each device afterwards.

## Update 53 (sw v75) – red boxes back on, using Gomella's Neonatology 8e (2020)
Source: `NICU_Lab_Reference_Values_Gomella8.xlsx` supplied by the unit. Only tests with a Gomella value are coloured; each column is checked for the baby's age on that date. Hover/long-press a red box to see the limit.

| Test | Red when | Gomella |
|---|---|---|
| TLC ×10⁹/L | < 6 or > 30 | Ch 78 p 707 |
| Hb g/L | ≥ 35 wk, day 1–28: < 130 · after day 28: term < 90, preterm < 70 · < 35 wk in first 28 days: below TOP-trial threshold (not Gomella – kept) | Ch 88 p 815 |
| Platelets ×10⁹/L | < 150 | Ch 128 p 1092 |
| Retics % | day 1: outside 3–7 · later term 4–5, preterm 6–10 | Ch 88 / 85 |
| PT / APTT s | above mean + 2 SD (term) or range (preterm 30–36 wk), day 1 / 5 / 30 | Table 92-1 p 840 |
| Fibrinogen g/L | outside the same table | Table 92-1 |
| Na mmol/L | outside 135–145 | Ch 10 / 69 |
| K mmol/L | outside 3.5–5.5 | Ch 10 / 65 |
| Urea mmol/L | > 5.4 (BUN 15 mg/dL – dehydration / renal) | Ch 86 |
| Creatinine µmol/L | term: day 1–2 > 88, day 3–6 > 71, day ≥ 7 > 53 · BW < 2500 g: > 141 · plus KDIGO rise (≥ 26.5 in 48 h or ≥ 1.5× lowest) | Ch 86 p 805 |
| Ca mmol/L | term < 2.0, preterm < 1.75; > 2.75 | Ch 91 |
| Ionised Ca mmol/L | < 1.0 (4 mg/dL) or > 1.35 | Ch 91 |
| Mg mmol/L | outside 0.6–1.0 | Ch 105 |
| PO₄ mmol/L | < 1.29 (4 mg/dL) | Ch 113 |
| TSB | at/above phototherapy level of the chart (unchanged) | |
| DSB µmol/L | > 17.1 if TSB ≤ 85.5, or > 20 % of TSB if TSB > 85.5 | Ch 98 p 891 |
| ALP U/L | preterm > 900; BW < 1000 g > 500; term – no flag | Ch 113 |
| TG mmol/L | > 2.26 (200 mg/dL) | Ch 11 / 13 |

**Not coloured (no Gomella range):** nRBC, CRP, PCT, INR, D-dimer, albumin, ALT, AST, GGT, vitamin D, PTH, BNP, troponin.
Note: the book prints iCa low as "< 1.2 mmol/L" but 4 mg/dL = 1.0 mmol/L – 1.0 is used.

### Files in this version
- **Upload to GitHub:** `index.html`, `sw.js` (nicu-duty-v75), `manifest.webmanifest`, `README-v2.md`.
- **Testing only:** the 3 JSON files and 3 demo HTML pages. **Reference:** `Fenton_2013_Preterm_Growth_Charts_calibrated.xlsx`.

## Update 54 (sw v76) – cleaner Today tab, new way to record changes
- **Header:** location shown as a large coloured badge (S1 blue · S2 green · S3 orange); bed chips at the top carry the same station colour. The repeated "ID · sex · BW" line is removed. Tile text is centred.
- **Open tasks:** one task per line.
- **Diagnosis / Current problems:** shown as a clear bullet list; tap the list to edit (one item per line).
- **Centiles:** the repeated "previous weight …" and "measured on …" lines are removed from the centile box.
- **Recording changes (all Today sections):** the "Time of these changes" bar and the "Last change" line are gone. Each section now has a **Changes · 24 h** box directly under its main settings (Respiratory: under mode / settings; Cardiovascular: under the inotropes; Fluids: under intake / IV fluid; other sections: at the bottom). Every change appears there at once with the day (Today / Yesterday) and time already filled in as *now* – change them if it happened earlier. The full log stays in History.
- **Cardiovascular:** inotropes / medicines first, then the change box; the inotrope "Change / DC time" is pre-filled with the current time.
- **POCUS lung US score in Today:** open only if a score was done in the last 2 days; otherwise folded (tap to open).

### Files in this version
- **Upload to GitHub:** `index.html`, `sw.js` (nicu-duty-v76), `manifest.webmanifest`, `README-v2.md`.
- **Testing only:** the 3 JSON files and 3 demo HTML pages. **Reference:** `Fenton_2013_Preterm_Growth_Charts_calibrated.xlsx`.

## Update 55 (sw v77)
- **Centile boxes** (Background birth / current, Today weight & growth): boxes stretch across the full line, centile centred, label shows only the measurement and chart (e.g. "Weight · Fenton 2013" or "WHO"). "Current measurements" heading shortened.
- **More room under values** in blood-gas, OI / OSI and centile boxes so no number is cut off.
- **Changes · 24 h box:** each change now starts with its **date and time** (pre-filled as now), followed by what changed. Changes made at the same moment (e.g. PEEP 6 → 7 and FiO₂ 40 → 35, or IVF 150 → 160 and fluid type) share one line with one date/time; changing that time moves all of them. Each item has its own × to remove it.

### Files in this version
- **Upload to GitHub:** `index.html`, `sw.js` (nicu-duty-v77), `manifest.webmanifest`, `README-v2.md`.
- **Testing only:** the 3 JSON files and 3 demo HTML pages. **Reference:** `Fenton_2013_Preterm_Growth_Charts_calibrated.xlsx`.

## Update 56 (sw v78)
- **Everything changed in Today goes to History:** besides the boxes already tracked, every other box in a Today section with a change log (Respiratory, Cardiovascular incl. PDA, Fluids incl. electrolytes / TPN additives, Abdomen incl. girth, Neuro, Infection, Jaundice, Lines, ROP, and the notes boxes) is now recorded as "old → new" with its time. It shows in that section's **Changes · 24 h** box and in **History → that system**.
- **Changes box layout fixed:** the day, time and AM/PM boxes no longer overlap the text (also on phones).
- **Words centred** inside selection and text boxes (e.g. Mode "Low-flow O₂", fluid type). Long free-text boxes stay left-aligned.

### Files in this version
- **Upload to GitHub:** `index.html`, `sw.js` (nicu-duty-v78), `manifest.webmanifest`, `README-v2.md`.
- **Testing only:** the 3 JSON files and 3 demo HTML pages. **Reference:** `Fenton_2013_Preterm_Growth_Charts_calibrated.xlsx`.

## Update 57 (sw v79)
- **Centred:** calculated single-value boxes (PND, CGA / PMA, IV rate, GIR, calories …) and short free-text boxes (e.g. Feeds) are now centred.
- **Numeta:** fluid type renamed "Numeta G13%E" (old saved "(preterm)" values are converted). With Numeta chosen only Numeta boxes show: Bag (3- / 2-chamber), Numeta volume, a new **Added to the bag** box (vitamins / trace elements – not in Numeta) and "Numeta gives". Lipid type, Dextrose %, GIR ordered, electrolytes and Aminoplasmin are hidden; "Numeta gives" notes that the lipid (olive + soya oil) is already in the 3-chamber bag.

### Files in this version
- **Upload to GitHub:** `index.html`, `sw.js` (nicu-duty-v79), `manifest.webmanifest`, `README-v2.md`.
- **Testing only:** the 3 JSON files and 3 demo HTML pages. **Reference:** `Fenton_2013_Preterm_Growth_Charts_calibrated.xlsx`.

## Update 58 (sw v80) – handover (SBAR)
- Bigger text throughout the SBAR view.
- No centiles in the handover (baby line, birth line); size at birth shown only if SGA / LGA.
- No repeats: BW only in Birth; diagnosis lines already in Current problems are not listed again; Hb not repeated in Labs when the Hb / TOP line is shown; awaiting cultures only under Pending.
- **Changes – last 24 h** (in Situation): every change recorded in Today, all systems, with time, listed once (instead of under each system).

### Files in this version
`index.html`, `sw.js` (nicu-duty-v80), `manifest.webmanifest`, `README-v2.md`.

## Update 59 (sw v81) – maternal investigations rearranged
1. Maternal blood group · antibody screen / anti-D · TLC · Hb · Plt (CBC).
2. **HVS (GBS)** – when a positive or negative result is chosen: antibiotic date & time, antibiotic (suggestions as you type), number of doses.
3. **HVS (other organisms)** – choose "Organism grown" to open the organism box (suggestions) and the same antibiotic boxes.
4. CRP · **PCT** (new) · urine analysis · CTG.
5. **Extra investigations** list with **+ Add investigation** (name + result, as many as needed).
- The separate "Other investigations" box is removed. Anything already written there is moved into the Extra investigations list ("Other investigations (earlier notes)"), and an old HVS "Other organism grown" result moves to the new other-organisms row – nothing is lost.
- HIV, HBsAg, syphilis and Extra screening (rubella / hepatitis C) stay, below these rows.
- GBS and other-organism antibiotics appear in the handover and work plan.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v81), `manifest.webmanifest`, `README-v2.md`.

## Update 60 (sw v82) – babies admitted from another hospital
- **Admitted from** has a new choice, **Other MOH hospital** (as well as Private hospital and Other hospital). For any of these, the Admission part of Birth shows: hospital name, **age at transfer** (automatic, from birth and admission time), **transport** and **reason for transfer**.
- New Background card **Referring hospital course**, shown only for these babies. It has one part per system: Respiratory (highest support, FiO₂ max, surfactant and time), Cardiovascular (inotropes, bolus), Fluids & feeds (IVF, feeds, lowest glucose), Infection (antibiotics and start time, culture site and time), Lines & tubes (up to 2 with insertion time), Neuro (seizures, cooling and start time), Investigations and other drugs given. Each part has a Details box.
- **Carry to Today** buttons add surfactant, antibiotics, the culture and lines into the normal lists with the time they were started at the other hospital. Day counts, logs and Changes · 24 h use that real time, and antibiotics show "Started at <hospital>".
- **Today tab:** Respiratory, CVS, Fluids, Infection, Lines and Neuro each show a purple **Before transfer · <hospital>** line with what was done there.
- **Handover:** B – Background has one "At <hospital> · <system>" line per filled system. The work plan has a **Before transfer** row.
- The old free-text box is now "Referring hospital – other details", for anything else.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v82), `manifest.webmanifest`, `README-v2.md`.

## Update 61 (sw v83)
- **Patient → Current measurements:** a first row shows the measurements themselves (weight g, length cm, head circ. cm, measured-on date, Edit). The centile boxes are in the row under it.
- **Referring hospital course** now uses the same boxes as Today:
  - **Respiratory:** the same mode list; choosing a mode opens the same settings (PIP, PEEP, rate, Ti, Vt, MAP, flow, FiO₂ max…).
  - **Cardiovascular:** inotropes 1–3, each with the drug list and highest dose in mcg/kg/min. Drug 2 appears once drug 1 is filled.
  - **Fluids & feeds:** total intake, IV fluids, the same fluid-type list, dextrose %, feeds (ml/kg/d or NPO), feed type, route, every … hours.
  - **Neuro:** anticonvulsant given (same drug list) and loading dose.
  - Values entered in the earlier version are kept: the old support and FiO₂ move into the new boxes, and old free text shows as "(earlier text)".
- **History:** Resp, CVS, Fluids, Infection, Lines and Neuro show the purple **Before transfer · <hospital>** line at the top, followed by the change log. Items carried to Today appear in the log at the time they were started at the other hospital.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v83), `manifest.webmanifest`, `README-v2.md`.

## Update 62 (sw v84)
- Antenatal: the **HIV, hepatitis & extra screening** part is removed. It still shows, as "earlier entries", only for babies who already have a value in it, so nothing saved is lost. The Hepatitis B vaccine / HBIG boxes in Birth now appear only for babies who already have HBsAg positive or a value in those boxes.
- Birth → Admission: **Transport** box removed.
- Referring hospital course → Infection: antibiotics are now rows like Today (drug with suggestions, start date & time, Day count, dose, unit, per, interval, route, dose to give). **+ Antibiotic** adds another row. Carry to Today copies each antibiotic with its dose. Antibiotics typed as text in v82–v83 are turned into rows automatically.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v84), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 63 (sw v86)
- Referring hospital course → Cardiovascular: inotropes now look like Today. Each of Drug 1–3 has started date & time, dose, then a panel with Change / DC time (dd/mm + time), New dose, **Change** and **DC**. Changes and DC are written in "Drug n – changes / DC".
- Inotropes still running at transfer get a **Carry to Today** button. It puts the drug in the first free Today inotrope row with its current dose and the start time from the other hospital (Day count correct). The changes at the other hospital are copied into the Today changes box, and History shows the start and each dose change at their real times.
- Doses typed as "Highest dose" in v83–v85 are kept as the dose.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v86), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 64 (sw v87)
- Referring hospital course → **Abdomen & renal**, after Cardiovascular, using the same choices as Today: abdomen, NEC (modified Bell), vomiting, gastric aspirate amount and colour, stool / meconium, urine output, creatinine, urea, Na, K, AXR, abdominal / renal US, surgery / procedure there (with time), and an **Other events** box.
- Cardiovascular: the details box is now **Other events** (hypotension, arrhythmia, echo, arrest / CPR…).
- New **Other events** box at the end of the card for anything else (e.g. events during transport).
- Abdomen & renal shows as "Before transfer" in Today → Abdomen and History → Abdomen, and as its own line in the handover. Other events appear in the handover under "Other".

### Files in this version
`index.html`, `sw.js` (nicu-duty-v87), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 65 (sw v88)
- Referring hospital course → Cardiovascular: **Fluid bolus** box removed.
- Abdomen & renal now has only: Abdomen · Gastric aspirate (No / Yes; Yes opens Amount and Colour) · Stool / meconium · Urine output · X-ray · Ultrasound · Other events. NEC, vomiting, creatinine, urea, Na, K and surgery boxes are removed.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v88), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 66 (sw v89)
- Referring hospital → Respiratory: label is now **Respiratory support on admission**.
- Labs: CBC and coagulation results are **no longer coloured red** (other tests unchanged). New **Hct (%)** row under Hb.
- Fluids: **Dextrose % and GIR fill each other automatically**. Type dextrose % and the GIR is worked out; type GIR and the dextrose % is worked out. If IV fluids or lipid change, the one typed last is kept and the other is recalculated.
- Today → Abdomen & renal: Abdomen, girth · **Gastric aspirate (No / Yes)**, where Yes opens amount and colour · vomiting, stool · urine output and fluid balance. **+ Losses**, **+ NEC staging** and **+ X-ray** buttons open those boxes only when needed. Losses opens both rows with their amounts.
- Inotropes (Today and referring hospital) and anticonvulsants: only Drug 1 shows. **+ Drug 2** appears once Drug 1 is filled, then **+ Drug 3**.
- Sarnat / Thompson tables: choices centred and bold.
- Drug list: **Melatonin** (HIE adjuvant) and **Aminophylline** added.
- **Changes · 24 h** boxes are closed until you tap them, show the count, and say "new – tap to check the time" after a change. Newest change is at the top.
- Neuro: **Reason cooling stopped early** box (with suggestions) appears when cooling is "Stopped early" or lasted under 72 h. It is shown in the handover and work plan.
- Antibiotics and other medications: **Change dose** button opens date & time + new dose. The change is written under the drug. Antibiotic changes go to History → Infection; other medicines go to a new **History → Medications** log, which also records stops, and to Today → Meds Changes · 24 h.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v89), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 67 (sw v90)
- Neuro: anticonvulsants are hidden until you press **+ Anticonvulsants**, the same as + Inotropes. Babies who already have an anticonvulsant entered still see it. Then **+ Drug 2** and **+ Drug 3** add more rows.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v90), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 68 (sw v91) – one sheet per day
- Each date now keeps its own sheet. Choosing a past date in the top bar (e.g. 28/10) shows the **Today** tab exactly as it was on that date. This covers Diagnosis & problems, weight, respiratory, CVS, fluids, abdomen, neuro, infection, jaundice, ROP and the shift plan, plus severity, if / then, parents and handover notes. The work plan and handover for that date are built from that sheet.
- You can change the sheet while viewing a past date. Changes are saved **to that date only**: later days are not changed. Logs record them with that date.
- If nothing was entered on a date, the sheet from the last earlier date is shown, and the banner says so.
- At midnight, or when the app is opened on a new day, the new day starts as a copy of the last sheet, the same as copying the paper sheet forward.
- Shared by all dates (not per day): Background (patient, antenatal, birth, referral), and items that carry their own date – blood gases, labs, BP readings, antibiotics and medicines, lines, cultures, imaging, transfusions, echo, scores – and the History logs.
- Sheets are kept for the last **30 days** per baby. Daily sheets start from this update, so days before it have no saved sheet.
- Future dates cannot be opened.
- Changes on different dates are never joined into one log line.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v91), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 69 (sw v92) – Discharge & save file
- Handover → **Discharge & save file** asks for the discharge date and outcome (Home, Transferred, Paediatric ward, Died, Other).
- It then saves the baby's **complete file** as one locked file (sync password): every daily sheet, all logs, results and background. You choose where it goes (Files / iCloud / AirDrop / email to yourself). The file is named e.g. `NICU-discharged-Baby-of-Mona-Ali-2026-10-31-locked.json`.
- After saving, the app asks before removing the baby from the device to free space. The removal also reaches your other device at the next sync.
- To see the baby again, tap **⇩ Receive** and pick the file (same sync password). The baby comes back with all daily sheets and can be discharged again.
- The handover shows "Discharged: date – outcome".
- Keep the files somewhere safe and follow your hospital's rules for storing patient data.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v92), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 70 (sw v93) – choose where to save
- Discharge & save file now lets you choose the place:
  - **Computer (Chrome / Edge):** a Save window opens. Pick the folder and file name.
  - **iPhone / iPad / Android:** the share sheet opens. Choose **Save to Files** and pick the folder (iCloud Drive, On My iPhone, a USB drive…), or AirDrop / email it to yourself.
  - If the phone blocks the share sheet after locking, a **Choose where to save** button appears to tap.
  - Mac Safari has no Save window, so the file goes to Downloads. Safari → Settings → General → "File download location: Ask for each download" makes it ask.
- Nothing is removed from the app unless the file was saved.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v93), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 71 (sw v94)
- Opening a date that has **no saved sheet** (e.g. a day before you started using daily sheets) no longer shows an empty page. It opens with the sheet of the nearest later date as a starting point (diagnosis, weight, support…). The banner says "no sheet was saved for this date … check and correct it".
- Anything you correct is saved to that date only. Later dates are not changed.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v94), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 72 (sw v95) – discharge window: save, share or print
After entering the discharge date and outcome, one window offers:
- **Save to a folder**
  - Chrome / Edge: a Save window opens to pick the folder.
  - Safari: the file goes to Downloads. To pick the folder every time: Safari → Settings → General → File download location → **Ask for each download**.
  - iPhone / iPad: use Share → **Save to Files** to pick the folder.
- **Share / AirDrop** (Mail, Messages; on iPhone / iPad also Save to Files).
- **Print / PDF** prints the baby's sheet. The window comes back afterwards.
- **Remove from this device** is only enabled after the file was saved or shared. **Keep baby in the app** closes the window without removing.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v95), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 73 (sw v96)
- Referring hospital course: **Investigations there** box removed. The part is now "Drugs given". Text written there before still shows, marked "earlier text".
- Referring hospital → Fluids & feeds now calculates like Today:
  - New **GIR** box, filled from dextrose %, and dextrose % is filled when you type GIR.
  - Total intake = IV fluids + feeds (fill any two).
  - A **Calculated** box shows IV rate (from birth weight), GIR from IVF, glucose from feeds, total glucose, and calories from IVF, from feeds and in total.
- Anticonvulsants:
  - Referring hospital: choosing a drug opens **loading dose, maintenance dose and interval**.
  - Today and referring hospital: a **Usual doses** box shows the usual neonatal loading and maintenance doses and interval for that drug (phenobarbitone, levetiracetam, phenytoin, fosphenytoin, midazolam, lidocaine, topiramate, pyridoxine). It also shows the loading dose in mg for the baby's weight. These are reminders only – the unit protocol and pharmacist decide.
- SBAR: "Changes – last 24 h" removed from Situation. Changes are still in each Today section and in History.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v96), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 74 (sw v97) – HIE: unit protocol and modified Sarnat form
- **Modified Sarnat – hourly exam** replaces the old Sarnat staging table. It matches the unit / Queensland form:
  - 8 rows (consciousness, spontaneous activity, posture, tone, suck, Moro, autonomic, seizures), each N / Mild / Mod / S / N/A with the form's wording.
  - Each column is one exam, with its actual date & time and the hour of life worked out from birth time.
  - Under each exam: **moderate / severe domains (of 6)** – suck and Moro count as one domain, primitive reflexes, scored by the worse of the two – and the **severity** (normal / mild / moderate / severe, + seizures).
  - Old Sarnat entries are converted automatically.
- **Cooling eligibility check – unit protocol:**
  - Eligibility: GA ≥ 36 wk; 35 wk → discuss with consultant; < 35 not eligible. BW < 1800 g → exclusion. BW below the 3rd centile → discuss with consultant. Age 6–24 h → discuss with consultant; > 24 h not eligible. Shows when the 6 h window ends.
  - Criteria A: pH ≤ 7.0 or base deficit ≥ 16. Or pH 7.01–7.15 / base deficit 10–15.9 on cord gas or a gas within 1 h, **plus any one** of: sentinel event, Apgar ≤ 5 at 10 min, ongoing resuscitation at 10 min. No gas → "gas needed".
  - Criteria B: taken from the **worst modified Sarnat exam in the first 6 h** (≥ 3 of 6 domains moderate / severe), or seizures (clinical, Neuro "confirmed", on the Sarnat exam, or on aEEG / EEG). A milder exam before 6 h shows "repeat hourly – exam can evolve". Mild only → "consult a neonatologist".
  - Absolute exclusions: severe anomaly / genetic syndrome / known metabolic disorder, severe uncontrolled bleeding (DIC).
  - aEEG / CFM (supportive, AAP 2026): upper and lower margin (µV) and continuous seizures → normal / moderately abnormal / suppressed / seizures. Not required to decide on cooling and must not delay it. An abnormal aEEG without criteria B → "repeat the Sarnat exam now".
  - **High-risk reminder** (unit 5.1.5) when the cord / first pH is < 7.1 and the baby does not meet criteria B: hourly Sarnat until 6 h (next due time), aEEG ≥ 6 h, start cooling at once if it worsens before the 6 h time. It also shows in the handover.
- The separate 6 neuro dropdowns in the check are no longer used; they show only for babies who already have them filled.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v97), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-referral-demo.html`.

## Update 75 (sw v98) – two cooling checks, Thompson revised, clearer design
- **Cooling eligibility – unit protocol & AAP 2026**: you enter the information once, in 5 numbered groups (time, perinatal asphyxia, encephalopathy, exclusions, aEEG). Two result cards side by side follow:
  - **Unit protocol** – as in Update 74. Criteria A needs any one of sentinel event / Apgar ≤ 5 / resuscitation at 10 min. 35 wk, weight < 3rd centile and 6–24 h → discuss with consultant. Includes the high-risk pH < 7.1 reminder.
  - **AAP 2026** – NICHD criteria. For pH 7.01–7.15 or no gas: an acute perinatal event **and** (Apgar ≤ 5 at 10 min or ventilation ≥ 10 min). 35 wk: select cases with the family. 6–24 h: small benefit. BW < 1800 g: outside trial criteria, discuss. Mild HIE: not recommended.
  - Each card has a large coloured result (✓ Eligible / Discuss with consultant / ✗ Not eligible / Incomplete – still needed) and a ✓ / ✗ / ? row for each criterion with the reasons.
  - The handover and work plan show both results.
- **Thompson score – serial exam** (as in the Thompson score document):
  - Wording: tone, consciousness, seizures, posture, Moro, grasp, suck, respiration, fontanelle.
  - Each exam has its date & time and hour of life.
  - Under each exam: **total / 22** and **severity band** (0 no abnormality · 1–10 mild · 11–14 moderate · 15–22 severe). Moderate and severe show in red.
  - New "Thompson score – criteria & bands" reference. It reminds you the score alone does not decide cooling.
  - Old Thompson entries keep their points.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v98), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 76 (sw v99)
- Modified Sarnat table: the rows now show the **6 domains** used for "≥ 3 of 6": 1 consciousness · 2 spontaneous activity · 3 posture · 4 tone · 5 primitive reflexes (suck and Moro, counted once using the worse) · 6 autonomic. **Seizures** are labelled "not one of the 6 (alone = criterion B)". The count row explains the rule.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v99), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 77 (sw v100)
- Modified Sarnat **overall stage** now follows the references: the level that most of the 6 domains fall in. A tie is decided by level of consciousness; if consciousness is not one of the tied levels, the more severe level is used.
- The cooling criterion is unchanged: ≥ 3 of 6 domains moderate / severe, or seizures. Within a domain the more severe sign is used (suck vs Moro).
- Sources (also shown in the app's Sarnat reference): NICHD NRN neurological exam (Shankaran, NEJM 2005); COMET Expanded Modified Sarnat SOP v3.3 (Imperial College, 2026); UC Davis HIE guideline (2026).

### Files in this version
`index.html`, `sw.js` (nicu-duty-v100), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 78 (sw v101)
- **Seizures removed from the modified Sarnat table.** They are not part of the Sarnat exam. Record them in the eligibility check (clinical seizures, or on aEEG); seizures alone meet criterion B. Seizures already entered in old Sarnat exams are moved to "Clinical seizures".
- Under each Sarnat exam:
  - **Domains at each level** (N · Mild · Mod · S, of 6)
  - **Moderate + severe domains – cooling count** ("– meets" when ≥ 3)
  - **Stage of encephalopathy** (the level most domains fall in; a tie shows "tie → consciousness")
- New **How to read the exam** box under the table explains grading, stage and the cooling count.
- Cooling eligibility header: capital letters, white on a teal bar. Group and card titles are also in capitals.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v101), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 79 (sw v102)
- Cooling check: the aEEG title keeps the lowercase "a" (**aEEG / CFM**) while the other titles stay in capitals.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v102), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 80 (sw v103)
- Cooling check: the "discuss" lines are now short – e.g. "GA 35+2 wk – discuss with consultant", "BW below the 3rd centile – discuss with consultant", "6–24 h of age – discuss with consultant". The result box says "Discuss with consultant – Meets A + B". The background details stay only in the reference note at the bottom.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v103), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 81 (sw v105)
- HIE explanations now open only when you tap them, laid out as short headed lists:
  - **Criteria summary – unit protocol & AAP 2026** (bottom of the cooling check): two side-by-side cards with eligibility, criteria A, criteria B, exclusions and notes.
  - **How to read the Sarnat exam – stage & cooling count** (under the Sarnat table).
  - **Modified Sarnat – criteria** and **Thompson score – criteria & bands**: the notes are now bullet points with the sources underneath.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v105), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 82 (sw v106)
- Cooling check → Perinatal asphyxia: the "gases & Apgar come from…" note is removed. A box now shows the values taken **automatically**: worst pH and BE within 1 h (with their source, e.g. cord 1) and Apgar 10 min from Birth. The manual pH / BE boxes appear only when no gas is found, or if they were already filled.
- Sarnat and Thompson exam columns: the × sits in the top corner and the date, time and AM/PM fit inside the column on computer, iPad and phone – no overlap. (Also fixed a broken style rule that made these columns too narrow.)

### Files in this version
`index.html`, `sw.js` (nicu-duty-v106), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 83 (sw v107) – smaller top part
- The "NICU Duty Sheet / PER-BABY FOLLOW-UP" title is removed. The top bar holds only floor, date, Send and Receive. The browser tab and home-screen name are still "NICU Duty Sheet".
- The "No backup yet / Last backup … days ago" bar is gone. When a backup is due, an **amber dot** shows on **⇪ Send**; holding the pointer on it (computer) shows how long ago the last backup was. Saving-error alerts still show as a bar.
- Baby file header: **location and name in one two-part label** – location in the station colour on the left, name on the right – on the same line as the severity.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v107), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 84 (sw v108)
- Top bar: **WCH | NICU** label in the top-left space.
- Footer: the "Saved on this device only… unit's policy…" sentences are removed. One short line remains: calculations are aids, double-check before acting.
- **Today → Cardiovascular redesigned** in four numbered parts:
  1. **Blood pressure** – BP readings with normal ranges and the BP reference tables.
  2. **PDA** – "+ PDA" opens status, size and course (conservative / medical / surgical, intervention date & details).
  3. **Medications** – inotropes ("+ Inotropes", then "+ Inotrope 2 / 3"); **PDA treatment** (drug, dose, interval, start date, course day); and a new list, **Other cardiovascular medications** (e.g. hydrocortisone, PGE1, sildenafil, antihypertensives), with dose, unit, interval, route, Day count, **Change dose** and **Stop**.
  4. **Echo** – "+ Echo" for a short summary; the latest TnECHO from the Diagnostics tab shows underneath.
  - Then CVS notes and Changes · 24 h.
  - Other cardiovascular medications also show in Meds (from other sections), the handover and the work plan. Stops and dose changes go to History → Medications.
  - Text written in the old "Other drugs" box still shows, marked "earlier text".
- **Referring hospital → Cardiovascular**: new boxes for **Blood pressure**, **PDA**, **Echo** and **Other cardiovascular medications** (with suggestions), plus the inotropes and other events. They show in "Before transfer" (Today, History) and the handover.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v108), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 85 (sw v109) – every system in clear parts
- Part titles are bigger (16 px), bold and in each system's colour, with a thicker bar. Box labels are bigger and bold. This applies everywhere in the app.
- Cardiovascular: the numbers are removed – Blood pressure · PDA · Medications · Echo.
- Today, every system is split into named parts:
  - **Weight & growth:** Measurements · Growth
  - **Respiratory:** Respiratory support (mode, settings, FiO₂, changes) · iNO (when used) · Chest X-ray · Surfactant · Caffeine · Blood gases · Lung ultrasound · notes
  - **Fluids & nutrition:** Intake · Feeds · Totals · Blood glucose & plan
  - **Abdomen & renal:** Examination · Urine output & fluid balance (+ Losses) · NEC & X-ray (+ NEC staging, + X-ray) · notes
  - **Neuro:** Cranial ultrasound · Anticonvulsants (+ Anticonvulsants) · Seizures & neurological examination · HIE & cooling · Neuromonitoring & MRI · notes, then the cooling check, Sarnat and Thompson
  - **Infection:** Sepsis · Antibiotics (now above the cultures) · Cultures & swabs · Notes
  - **Jaundice:** Bilirubin · Phototherapy & thresholds · BIND-M (when used)
  - **ROP:** Screening · Result & follow-up
- Lines & tubes, Medications and Plan are single lists and stay as they are.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v109), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-HIE-demo.html`.

## Update 86 (sw v110)
- Cooling check: once cooling has started, the result reads "MET criteria – cooling started <date / time>" instead of "start cooling before…" (cards, handover and work plan).

### Files in this version
`index.html`, `sw.js` (nicu-duty-v110), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`, `NICU-HIE-demo.html`.

## Update 87 (sw v111)
- Removed the explanation sentences under Blood pressure readings and under the medicine lists (antibiotics, other medications, cardiovascular medications).
- **Blood glucose** (Fluids → Blood glucose & plan) is now a list of readings. **+ Blood glucose** adds a row with date & time, value (mmol/L) and action taken. Each reading is marked **Low (< 2.6)**, **High (> 10)** or **In range**. The latest reading, with its time and action, goes to the handover and work plan. A value in the old single box still shows, marked "earlier entry".
- Abdomen: **abdomen, girth, vomiting and stool** on the first line; gastric aspirate (amount, colour) on the second.
- Anticonvulsants: the "usual doses" boxes are removed (Today and referring hospital).

### Files in this version
`index.html`, `sw.js` (nicu-duty-v111), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 88 (sw v112)
- **Diagnosis first line (automatic)**, in capitals, by gestational age at birth (WHO preterm groups, ACOG/SMFM term groups): EXTREMELY / VERY / MODERATE / LATE PRETERM, EARLY / FULL / LATE TERM or POST-TERM INFANT, then GA and birth weight. "– MICROPREEMIE" is added when GA < 26+0 or BW < 800 g. It shows above Diagnosis (Patient and Today) and is the first Dx line in the handover and work plan.
- **Diagnosis & current problems carry forward:** a later date with no entry shows the last earlier diagnosis / problems. If you change them on a past date, later dates that still had the old text (or nothing) are updated; dates you changed separately keep their own text.
- **Antenatal steroids:** Given / None / Unknown. Each course has **first-dose date**, **regimen** (Dexamethasone 6 mg IM q12h × 4 · Dexamethasone 12 mg IM q24h × 2 · Betamethasone 12 mg IM q24h × 2 · Other), **doses received** and **last dose**. The status is worked out: **complete** or **incomplete (n of N doses)**, plus the time from last dose to birth (< 24 h, > 7 days). **+ Repeat course** adds a second (rescue) course. Old answers are converted.
- **MgSO₄:** No · Loading dose only · Loading + maintenance (complete) · Started – still running at birth · Unknown, with start time.
- **Antenatal US** shows as bullet points.
- The footer line about calculations is removed.
- **Surfactant dose times** now have a calendar.
- **Feed frequency:** every 1 / 2 / 3 / 4 h or **Continuous (milk drip)** (Today and referring hospital).
- **Neuro exam:** **Reflexes** (appropriate for GA / diminished / absent / exaggerated / asymmetrical) + comment, and **Clonus** (no sustained clonus / unsustained / sustained / asymmetrical) + number of beats + comment, each on its own line.
- **TOP transfusion box:** Hb can be entered in g/dL (e.g. 10.7) or g/L (107); it is compared correctly. Three boxes: threshold (g/L and g/dL), latest Hb, and **PRBC transfusion: Indicated – 15 ml/kg / Not indicated**. Only the week of life / support line remains under them. The box is hidden for term babies.
- **Work plan weight:** centile only (e.g. "32nd centile"), without the chart name.
- **Drug suggestions:** Benzylpenicillin (Penicillin G), Procaine penicillin, Benzathine penicillin.
- **New Background section – Examination & anomalies:** dysmorphic features (none / minor / suspected / known syndrome + description), cleft lip / palate (type + details), other congenital anomalies (bullets), genetics / plan, notes. It shows as "Anomalies" in the handover and work plan.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v112), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 89 (sw v113) – Newborn examination
Background → **Newborn examination** (replaces "Examination & anomalies"; data already entered is kept):
- **Examination:** examined at / by, then one line per area – skin, head, eyes (+ red reflex), ears, mouth & palate (+ cleft type), neck & clavicles, chest, heart & pulses, abdomen (+ cord vessels), genitalia (+ testes for boys), anus, spine (+ sacral dimple), limbs & digits, hips (+ hip risk factor), tone & reflexes, dysmorphic features. Each is Normal / Abnormal / Not examined; Abnormal opens a findings box.
- **✓ All normal** fills every area not yet answered with Normal (red reflex present, 3 cord vessels, testes descended, no dimple, no dysmorphism). Then change only the abnormal ones.
- **Follow-up from the examination** – tasks appear automatically, each with To do / Booked / Done / Not needed:
  - cleft → feeding plan, plastic / ENT, hearing
  - abnormal red reflex → urgent ophthalmology
  - heart / pulses → echo, cardiology
  - single umbilical artery → renal US
  - undescended testis → re-examine, surgical referral if persistent
  - genital finding → senior review / urology
  - anal anomaly → surgical review
  - high-risk dimple or spine finding → spinal US
  - abnormal hips → hip US + orthopaedics
  - hip risk factor → hip US at about 6 weeks
  - suspected / known syndrome → genetics
- **Syndrome work-up** (when a syndrome is suspected or known): karyotype / microarray, echo, renal US, cranial US, eye exam, hearing, genetics review – Planned / Sent / Done – normal / Done – abnormal (+ result) / Not needed; genetics notes.
- **Discharge examination:** examined at / by, red reflex, hips, heart & femoral pulses, testes, plus a summary of hearing, CCHD and newborn screening.
- Handover: abnormal findings under **Examination**. Open follow-up tasks and work-up items appear under **Pending**. The work plan shows "Exam / anomalies" and "Follow-up".
- **⚠ Anomaly** flag in the baby header and on the bed card for congenital anomalies only (dysmorphism, cleft, abnormal eyes / ears / mouth / neck / genitalia / anus / spine / limbs / hips, abnormal red reflex, single umbilical artery, undescended testis, high-risk dimple, other anomalies). Findings like caput or low tone are not flagged.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v113), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 90 (sw v114) – simpler newborn examination
- Each part is Normal / Abnormal / Not examined only. **Abnormal opens a Findings box written as bullet points** (one finding per line). The examples are shown inside the box.
- **Umbilical cord** is its own part, separate from Abdomen.
- Removed the extra boxes: red reflex, testes, cord vessels, sacral dimple and hip risk factor (write these in the findings of eyes, genitalia, cord, spine or hips).
- Removed the **Follow-up from the examination** and **Discharge examination** parts.
- Kept: All normal, dysmorphic features (findings as bullets), other anomalies, syndrome work-up, notes, and the ⚠ Anomaly flag.
- Answers in the removed boxes are moved into the matching findings (e.g. "single umbilical artery" → Umbilical cord, "undescended testis" → Genitalia).

### Files in this version
`index.html`, `sw.js` (nicu-duty-v114), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 91 (sw v115) – compact top area
- **One row:** WCH NICU · baby cards · floor, date, Send, Receive. The top bar went from about 205 px to about 80 px on a computer.
- **Slimmer baby cards:** location and bed on one line, name under it. The ⚠ anomaly mark no longer covers the bed number. Cards scroll sideways when there are many babies.
- **Phone:** Send / Receive show as icons (⇪ ⇩), the WCH NICU label is hidden to save space, and the baby cards are on the second row. The top bar is about 120 px instead of about 170 px.
- **The top bar tucks away while you scroll down** and comes back as soon as you scroll up a little. The tabs and system buttons stay pinned at the top.
- **System buttons** (Dx, Weight, Resp…) are on one line without numbers and scroll sideways on a phone. The tabs are slightly shorter.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v115), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 92 (sw v116)
- System buttons (Dx, Weight, Resp, CVS…) are in colour again while staying small: each has its system's colour as a dot, coloured text, a light tint and a coloured border. This matches the colour of the section it opens, in light and dark mode. A section with changes today has a stronger coloured border.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v116), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 93 (sw v117)
- The automatic classification line is now **the first bullet inside the Diagnosis box**, not a separate box above it, e.g. "VERY PRETERM INFANT, GA 30+3 WEEKS". Birth weight is no longer written in it; "– MICROPREEMIE" is still added when GA < 26+0 or BW < 800 g.
- The line updates itself when GA or birth weight changes. If it is deleted, it comes back. It appears once in the handover and work plan (as part of the diagnosis).

### Files in this version
`index.html`, `sw.js` (nicu-duty-v117), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 94 (sw v118)
- Classification line shortened to e.g. **"VERY PRETERM GA 30+3 WEEKS"** (no "INFANT", no comma; "– MICROPREEMIE" when it applies). Lines in the old format are replaced automatically.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v118), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 95 (sw v119)
- Classification line format: **"EXTREMELY PRETERM (GA 25+4 WEEKS) – MICROPREEMIE"** – GA in brackets. Older formats are replaced automatically.

### Files in this version
`index.html`, `sw.js` (nicu-duty-v119), `manifest.webmanifest`, `README-v2.md`. Test only: `NICU-3-cases-demo.html`.

## Update 96 (sw v120)
- Blood glucose: the date & time box opens the calendar.
- Weight change: previous weight is taken from the earlier daily sheets (e.g. 02/11 → 03/11), with g/day and % from birth weight.
- Chest X-ray box: bullet points.
- "Plan for this shift" renamed **Plan**; the time box for tasks is removed (Today, work plan, handover).
- SBAR view: every item is a bullet point; items with several parts are listed as sub-bullets.
- Bed buttons: the small ⚠ anomaly mark is removed (it looked like a question mark); the ANOMALY label in the baby header stays.
- Print / PDF: new **Patient data** box at the top (baby details, measurements at birth and now with centile beside each, weight change, diagnosis). No growth-chart names anywhere. Each entry prints as its own bullet line under clear section headings; repeated patient boxes and empty boxes are not printed.

### Files in this version
index.html · sw.js (nicu-duty-v120) · manifest.webmanifest · README-v2.md

## Update 97 (sw v121)
- Helper sentences removed from the screens (e.g. "same boxes as Today → …", "sets every part not yet filled to Normal …", "same list as …", gas and BP explanations).
- Weight change: every weight is kept with its date, so the box shows **↑/↓ grams from the previous weight** (date), g/day, and % from birth weight.
- All date & time boxes (blood pressure, blood glucose, change times and others) open the calendar. Safari was closing the calendar in boxes inside a label; fixed.
- Plan: the task box spans the whole line.
- Status: If / then, Parents updated and Other handover notes show as bullet points.
- New **PDF** button (next to Print): makes a real PDF file of the baby's sheet (Patient data first, bullet lines by section), then Share / Save. Works in the installed iPhone app, where Print does not open. The "Print did not open" window also offers **Save PDF**.

### Files in this version
index.html · sw.js (nicu-duty-v121) · manifest.webmanifest · README-v2.md

## Update 98 (sw v122)
- Weight change: only "Decreased / Increased … g from previous weight"; the box spans the whole line.
- Blood glucose: the Low / High / In range label sits level with the glucose value.

### Files in this version
index.html · sw.js (nicu-duty-v122) · manifest.webmanifest · README-v2.md

## Update 99 (sw v123)
- "Bed" renamed **Room** (top buttons, header, Room box, print).
- Date boxes show **dd/mm** (no year) and open the calendar when tapped – blood gas columns, BP, blood glucose and all date & time boxes.
- Labs: red highlighting removed (no unit-approved neonatal reference ranges). Bilirubin keeps its jaundice-chart flag; the TOP transfusion thresholds stay.
- Weight change: compares with the weight entered on an earlier day ("Decreased / Increased … g from previous weight"); shows "No previous weight" when there is none.
- Layout: boxes stretch to fill each line (no empty space at the right edge); blood gas / lab tables use the full width.
- Blood glucose: Action / comment in its own framed box under each reading.
- PDF: on a computer (Chrome / Edge) a "Save as" window opens to choose the folder; on iPhone / iPad the share sheet opens (Save to Files → choose folder); Safari on Mac saves to Downloads.

### Files in this version
index.html · sw.js (nicu-duty-v123) · manifest.webmanifest · README-v2.md

## Update 100 (sw v124)
- Lab / gas tables: the test-name column is only as wide as its text; the value columns share the rest of the line.
- Blood glucose: Low / High / In range now shows inside the glucose box.
- Lines & tubes: new type **Peripheral arterial line (PAL)**.

### Files in this version
index.html · sw.js (nicu-duty-v124) · manifest.webmanifest · README-v2.md

## Update 101 (sw v125)
- "Print did not open" window shortened for iPad and computer: Save PDF → choose the folder.

### Files in this version
index.html · sw.js (nicu-duty-v125) · manifest.webmanifest · README-v2.md

## Update 102 (sw v126)
- Handover: for babies well above birth weight (chronic cases) the weight line shows the birth weight instead of a large "% above BW".

### Files in this version
index.html · sw.js (nicu-duty-v126) · manifest.webmanifest · README-v2.md

## Update 103 (sw v127)
- Print / PDF inside a preview window (a file opened inside another app, where printing and saving are blocked): a window now shows the print layout with **Download PDF** and **Open in new tab**, plus a note to open the file in Safari / Chrome.

### Files in this version
index.html · sw.js (nicu-duty-v127) · manifest.webmanifest · README-v2.md

## Update 104 (sw v128)
- **Daily sheets:** anything entered on an earlier date (caffeine, surfactant, inotropes, all Today boxes) now carries forward to the later days that had not changed it.
- **Obstetric & labour:** new "Maternal history (previous admissions, other relevant data)" box (bullets); Pregnancy and Para on one line; antenatal steroids on one line – Given/None/Unknown · Regimen · Doses given · Date & time · Course status (repeat course the same line); first-dose date box removed.
- MgSO₄ started: date only.
- Maternal investigations: HVS (GBS) · Antibiotic · Antibiotic date (no time, no number of doses); HVS other organisms moved to Extra investigations; Urine culture – date + result (organism suggestions incl. Candida growth).
- Extra investigations: choose the investigation → Date (no time) + Result with organism suggestions.
- Delayed cord clamping: "No" → "Not done".
- Size at birth: SGA (< 10th centile), AGA (10th–90th centile), LGA (> 90th centile).
- Bullet points in: Others (antenatal), Fluid & feed plan, Respiratory / CVS / Abdomen / Neuro / Infection notes, Culture notes, Bedside cranial US, Echo findings, X-ray, Growth and Examination notes.
- Weight: change from the previous weight; from birth weight only when no weight was entered before.
- Work plan: Age = GA · PND · CGA.
- Last labs (work plan, handover): grouped – CBC & infection, Coagulation, RFT & electrolytes, LFT & bone, Cardiac, Special.
- PDF: a PDF window opens with Save PDF (iPad: Save to Files → choose folder; Chrome/Edge: choose folder; Safari Mac: Downloads) and Open PDF.

### Files in this version
index.html · sw.js (nicu-duty-v128) · manifest.webmanifest · README-v2.md

## Update 105 (sw v129)
- Inotropes: one line per drug – Inotrope · Started · Dose | Change time · New dose · Change · DC. The "Inotrope … – changes / DC" text box is removed.
- Today sections (Respiratory, CVS, Fluids, Abdomen, Neuro, Infection, Lines, Meds, Jaundice, ROP): the "Changes · 24 h" boxes are removed – every change is recorded in the History tab only.

### Files in this version
index.html · sw.js (nicu-duty-v129) · manifest.webmanifest · README-v2.md

## Update 106 (sw v130)
- Respiratory support, IV fluids and Feeds: each on one framed line with a **Change time** box at the end (blank = now). Type the new values in the same boxes; the changes go to History at that time.

### Files in this version
index.html · sw.js (nicu-duty-v130) · manifest.webmanifest · README-v2.md

## Update 107 (sw v131)
- Respiratory support, IV fluids and Feeds: the current values stay on top; under them a **Change** box – Time (now, can be changed) · New mode / new values (grey = current value) · **Change** button. Feeds has an **NPO** button. Changes are saved and recorded in History at the chosen time.
- The "Change time" box from v130 is replaced by this Change box.

### Files in this version
index.html · sw.js (nicu-duty-v131) · manifest.webmanifest · README-v2.md

## Update 108 (sw v132)
- Medications (Other cardiovascular medications, Current medications, Antibiotics): each drug has its current details on top and a **Change / DC** box under them – Time · Dose · Interval · Route · **Change** · **DC** (press DC twice). Changes and stops go to History at the chosen time; DC moves the drug to Previous medications. The old "Change dose" and "Stop" buttons are replaced.

### Files in this version
index.html · sw.js (nicu-duty-v132) · manifest.webmanifest · README-v2.md

## Update 109 (sw v133) – professional EMR design
Visual layer only (`<style id="ds2">`, screen only). No field, label, section, calculation, storage, export, print or saving logic changed; all ids kept.
- Calm clinical palette: white panels on a light grey-blue background, one teal accent; section colours kept only as a thin marker and the section number.
- Section headers: white, clear title, number badge, left accent; part headings with a small marker.
- Patient summary: neutral tiles (label + large value), selected tab filled in teal, neutral section shortcut chips with coloured dot.
- Fields: consistent height and radius, clear hover and focus ring, invalid fields outlined red, text left-aligned like an EMR (date/time and table cells unchanged), larger readable labels.
- Buttons, add buttons, tables, change boxes, SBAR and work plan cards: same radius, border and soft shadow.
- Respects "reduce motion"; dark mode kept.
- Print: unchanged A4 layout; the new Change boxes are not printed.

### Files in this version
index.html · sw.js (nicu-duty-v133) · manifest.webmanifest · README-v2.md

## Update 110 (sw v134)
- Values in boxes are centred again (as before the redesign).
- Larger text across the form: values 18 px, labels 16 px, part headings 15.5 px, section titles 20 px, summary values 22 px, box height 48 px. The top bar keeps its compact size.

### Files in this version
index.html · sw.js (nicu-duty-v134) · manifest.webmanifest · README-v2.md

## Update 111 (sw v135)
- Caffeine removed from Respiratory. It is now a medication (Today → Medications → + Other medication → "Caffeine citrate").
- Caffeine already entered in Respiratory moves automatically to Medications (dose, unit, interval, route, start date kept) and the old boxes are cleared.
- Medications with a loading dose (caffeine, phenobarbital, aminophylline / theophylline, levetiracetam, phenytoin, fluconazole, digoxin) show two lines: **Loading** – loading dose (mg/kg), given date & time, loading to give (mg at current weight) – and **Maintenance** – dose, unit, per, interval, route, dose to give. Handover / print: "loading 20 mg/kg, maintenance 5 mg/kg/day q24h".

### Files in this version
index.html · sw.js (nicu-duty-v135) · manifest.webmanifest · README-v2.md

## Update 112 (sw v136)
- Colour pattern back, softly: each section has its colour on a thin top line, a light tint in the header, the title and a filled number badge; section shortcut buttons are lightly tinted in their colour; summary tiles have their colour on top with a light tint (values centred). Everything else from v133–v135 kept (calm background, centred larger text, Change boxes).

### Files in this version
index.html · sw.js (nicu-duty-v136) · manifest.webmanifest · README-v2.md

## Update 113 (sw v137)
- Scrolling down: when the top part hides, a slim strip shows the room, baby's name, ID and severity above the tabs.
- Typing in long text boxes no longer makes the page jump up (e.g. "Other events at the referring hospital").
- Referring hospital course: bullet points in Echo, Details (Resp, Fluids, Infection, Lines, Neuro), Other events (CVS, Abdomen & renal, Other); "Referring hospital – other details" in bullets.
  - Other cardiovascular medications: each drug on its own row with dose, unit, per, interval, route, start.
  - Neuro: Seizures and Anticonvulsant (loading, maintenance, interval) on one line; the cooling box is shown only if it was filled before.
  - Blood culture: result box (organism suggestions).
  - New parts: **Investigations there** (blood gases, CBC & CRP with date, coagulation with date, profile, swabs / other cultures, imaging), **Medications given there** (one row per drug), **Consultations there**. All appear in the handover "Before transfer" summary.
- Syndrome work-up: a date box (no time) beside each item.
- Birth → Admission: **+ Transferred out & readmitted** – transferred out on (date), to hospital, reason / intervention, readmitted on (date & time), from, time away, course at the other hospital (bullets). Shown in the handover "Admitted" line.
- **Surgical notes** section in Today, shown automatically when a diagnosis / current problem is surgical (e.g. laparotomy, NEC perforation, atresia, gastroschisis, CDH, stoma, ligation, shunt, post-op…): operation, date, post-op day, surgeon / team, operative findings, drains / stoma / wound, surgical plan, surgical team notes (bullets). In handover and work plan.

### Files in this version
index.html · sw.js (nicu-duty-v137) · manifest.webmanifest · README-v2.md

## Update 114 (sw v138)
- Birth: the Cord & admission blood gases table now comes before the Admission part (Apgar → blood gases → Admission).

### Files in this version
index.html · sw.js (nicu-duty-v138) · manifest.webmanifest · README-v2.md

## Update 115 (sw v139)
- **Admission** is now its own section in Background, below Newborn examination (Patient · Antenatal · Birth · Exam · Admission · Referral): admission date & time, from, hospital, temperature + check, age at transfer, reason, transfer out & readmission, referring hospital other details.
- Birth: Apgar → Cord & admission blood gases → Hepatitis B part.
- History tab: new first card **Admission & transfers** – admitted (date, from, age), temperature, reason, transferred out, readmitted (time away), course at the other hospital.
- SBAR Background and work plan: the line is now called **Admission** (with transfer out / readmission), followed by the course at the other hospital.

### Files in this version
index.html · sw.js (nicu-duty-v139) · manifest.webmanifest · README-v2.md

## Update 116 (sw v140)
- Blood glucose: each reading on one line – Date & time · Glucose (with Low / High / In range) · Action / comment · ×. (On iPad / phone the action moves under.)
- Weight & growth: Measurements (weight, length, head circ., measured on) → Centiles → Growth (weight change, growth notes).
- Respiratory: Respiratory notes box directly after Respiratory support (after its Change box).
- Fluids: Glucose ordered as GIR · Dextrose % · Dextrose % for this GIR on one line.

### Files in this version
index.html · sw.js (nicu-duty-v140) · manifest.webmanifest · README-v2.md

## Update 117 (sw v141)
- Work plan → Plan: each task now uses the full line (the empty time column was squeezing the text); the "Add task" box is full width.

### Files in this version
index.html · sw.js (nicu-duty-v141) · manifest.webmanifest · README-v2.md

## Update 118 (sw v142)
- Respiratory: Blood gases (last 2) directly under Respiratory support, then Respiratory notes, CXR, surfactant, lung US.
- Cardiovascular: Blood pressure → Inotropes → PDA (with PDA treatment) → Other cardiovascular medications → Echo.
- Medications: the Change / DC box starts at the beginning of the line; drugs with a loading dose look like the other medicines – one line: Loading dose · Maintenance dose · Unit · Per · Interval · Route · Dose to give.
- Referring hospital: a time box for each surfactant dose (Dose 1 / 2 / 3, carried to Today); Lowest glucose on the IV fluid line; Profile as separate boxes like CBC (date, Na, K, Cl, urea, Cr, Ca, Mg, PO₄, TSB, ALT, albumin) + Other results.
- Whole form: a box that was alone on its line now reaches the end of the line (boxes aligned).

### Files in this version
index.html · sw.js (nicu-duty-v142) · manifest.webmanifest · README-v2.md

## Update 119 (sw v143)
- **Daily round (A3)** – new view (Work plan → "Daily round (A3)", or the baby's "Daily round (A3)" button). Same layout as the unit's round endorsement sheet (A3 landscape): Unit census pages (4 beds per page: bed, name/MRN, CGA/PND, weight, resp support, feeds/IVF, main issue/pending/plan, status), then one page per baby (patient, diagnosis & problems, respiratory with mode ticks, settings, 2 blood gases, X-ray, respiratory notes, cardiovascular, PDA/echo, CNS, infection & lines, fluids/renal/feeds, blood sugars, UOP, abdomen, 2 lab sets, current medications, plan) – all filled automatically from the form. Long text shrinks to fit its box. **Print (A3)** prints it; **Save file** gives a file to open in Safari / Chrome and print (iPad app).
- Scrolling strip: B/O + first name + first letters of the 2nd and 3rd names, no ID, larger text.
- Dates: on a sheet date, a date after that day cannot be entered (e.g. sheet 11/10 → transfer 12/10 refused; the calendar stops at the sheet date). Planned dates (syndrome work-up, ROP action) are allowed.
- Earlier dates no longer show data from later dates: a date with no sheet starts empty (it no longer copies a later day), Background / admission / readmission boxes filled on a later date (or dated later) are hidden on earlier dates, and list rows and History entries dated later are not shown. Everything comes back on the later dates.

### Files in this version
index.html · sw.js (nicu-duty-v143) · manifest.webmanifest · README-v2.md

## Update 120 (sw v144)
- Name: **Daily round** (buttons and page title; Print button simply "Print").
- Readmission: when a baby is transferred out / readmitted from another hospital, the **Referring hospital course** section and "Referring hospital – other details" now appear (the other hospital's name is used), and its summary shows in the handover and work plan ("Other hospital (before readmission)").

### Files in this version
index.html · sw.js (nicu-duty-v144) · manifest.webmanifest · README-v2.md

## Update 121 (sw v145)
- **Transfer out & readmission** is its own section in Background (after Admission). It appears when you press "+ Transferred out & readmitted" in Admission (or when it has data).
- The **Referring hospital course** section appears with it (and, as before, when the baby was admitted from another hospital).

### Files in this version
index.html · sw.js (nicu-duty-v145) · manifest.webmanifest · README-v2.md

## Update 122 (sw v146)
- Background: **Transfer out / discharge / death** is its own section (Outcome: Transferred out / Discharged home / Died, date, to hospital + reason, or cause of death, notes). Opened with "+ Transferred out / discharged / died" in Admission.
- **Readmission** is a separate section (readmitted on, from, time away, course at the other hospital), opened with "+ Readmitted".
- Referring hospital course now appears with Readmission (or private / other-hospital admission) only, not with transfer out alone.
- History and SBAR show the outcome.

## Update 123 (sw v147)
- Section renamed **NICU outcome** (button "+ NICU outcome"). Outcome: Discharged home / DAMA / Transferred to other hospital / Transferred to another department / Died.
- To hospital (other hospital), To department (another department), Reason (transfers, DAMA), Cause of death (died). Older "Transferred out" entries become "Transferred to other hospital".

## Update 124 (sw v148)
- Daily round: support-mode ticks and settings text shrink to stay inside their boxes (also re-checked before printing and when a saved round file is opened). Settings no longer repeat the ticked mode; Amplitude/Frequency shortened to Amp/Freq.

## Update 125 (sw v149)
- Metronidazole added to the drugs with a loading-dose box.
- Antenatal MgSO₄: Course status chip (green Complete / amber Incomplete) like antenatal steroids.
- Back-dated sheets: Diagnostics (blood gases, labs, TnECHO and other sheet columns), latest gas / X-ray / TSB / echo boxes, SBAR and work-plan summary leave out anything dated after the open date.

## Update 126 (sw v150)
- SBAR: no MRN in the heading line.
- NICU outcome: Outcome box wide enough for "Transferred to other hospital / another department".
- Loading-dose drugs: loading dose shows only on the start day (and in the referring-hospital record); afterwards only the maintenance dose.
- Current medications: "+ Stat medication" opens stat doses (drug, dose, given at); only that day's doses show; each is logged in History.
- Background jump button "Referring H course".
- Referring hospital course: Cardiovascular = BP · PDA, Echo, Other events; then "Inotropes & cardiovascular medications" together. "+ Surgical notes" (operation, date, surgeon, findings, drains/stoma/plan). "+ Investigation" lines (name, date, result). Transfusions there.
- Medications given there / cardiovascular medications there: Change / DC like everywhere; not-DC'd ones appear in Today (Current / cardiovascular medications, Day 1 = start there); start, changes and DC go to History.

## Update 127 (sw v151)
- Removed the "Anomaly" badge from the top patient strip (anomalies still show in Exam and SBAR).

## Update 128 (sw v152)
- SBAR: "Stat today" line lists stat doses given on that day.

## Update 129 (sw v153)
- Drop-down boxes widen to show the whole chosen text (e.g. steroid regimen, MgSO₄, NICU outcome); the line wraps instead of cutting words.
- Current medications: Stat medication moved to the end. "From other sections" now shows antibiotics and cardiovascular medications as full rows (Change / DC), inotrope dose and anticonvulsant maintenance / interval – the same data as in their own sections, so a change in either place shows in both.
- "Before transfer · referring hospital" lines removed from Today; shown only in History, as a list under each system.

## Update 130 (sw v154)
- Daily round – Unit census: Name column shows the name with diagnoses and current problems (no MRN); last column is Pending / Plan.

## Update 131 (sw v155)
- Feeds: NPO day count (Day 1 = first day of the current NPO run); "Trophic" option with volume per feed (ml) + frequency → ml/kg/d; frequencies every 6 h and every 12 h.
- Bullet boxes: lines written on an earlier day show their date and PND; sub-levels by starting a line with ">" (○) or ">>" (■).
- Referring hospital: "Respiratory support"; "Surgical notes" (operation, findings, drains/stoma/wound as bullets); antibiotics there have Change / DC (DC'd ones are not carried to Today).
- Lines: CVC added; "+ Extravasation" (date/time, site, infusate, grade, management, follow-up).
- Drugs: teicoplanin (loading + maintenance), cisatracurium, dexmedetomidine (Precedex), clonazepam, ferrous sulphate, domperidone, fusidic acid (Fucidin) cream, dexpanthenol (Bepanthen).
- Labs: CSF group (WBC, RBC, neutrophils, protein, glucose, paired blood glucose, Gram stain, culture).
- TnECHO PDA exam shows under PDA in Today Cardiovascular; other TnECHO exams under Echo.
- Last 2 gases: "Action taken" box under each gas (also a row in the gases sheet).
- Stat medication: drug · dose · unit · date & time.
- Jaundice: guideline automatic (< 35 wk NICE, ≥ 35 wk AAP), can be changed; albumin + bilirubin/albumin ratio (AAP exchange-consideration levels 8.0 / 7.2 / 6.8) when TSB is within 50 µmol/L of exchange or albumin entered.
- PROM duration in hours or days.
- Unit census columns: Bed · Name/diagnosis & problems · CGA/PND/weight · Respiratory (support, surfactant, caffeine, last BGA) · Cardiovascular (last BP, inotropes, CV medications, PDA) · Abdomen/renal/lines (abdomen, UOP, TFI, feeds/IVF, central lines) · Last investigations · Status & plan.

## Update 132 (sw v156)
- Gas "Action taken": bigger box with a bullet on each line (Diagnostics sheet and Today last 2 gases).
- Antenatal steroids / MgSO₄: "Course status" boxes removed; the Regimen box (steroids) and MgSO₄ box turn green = complete, orange = partial, red = not given.
- Labels and units on one line in rows (e.g. blood glucose row) so boxes line up.
- Jaundice: B/A ratio only ≥ 35 wk; "TSB vs phototherapy / exchange level" boxes removed; threshold sources as bullet points incl. B/A values; levels box full width.
- POCUS lung ultrasound in Today: date + score table; zones in a fold.
- Extravasation: opens only with the button; otherwise a one-line summary with "Open".
- Stat medication: Route added.

## Update 133 (sw v157)
- Last TSB follows the newest TSB in the lab table automatically (date from the lab column; time kept for the same day, otherwise 00:00 with "set the TSB time").
- Blood gases: Glucose and iCa rows; a gas glucose is added to the blood glucose list ("from gas"), kept in step. Fluids: "Latest electrolytes (lab and gas)" box.
- Medications (Today, cardiovascular, antibiotics): "⚠ Weight up/down > 10 % since this dose was checked – recheck dose" with a "Dose checked" button.
- Diagnosis & current problems are entered once (Today → Dx); Background → Patient shows them with an Edit button. Echo free-text box renamed "Other echo (cardiology / outside TnECHO)".

## Update 134 (sw v158)
- Diagnostics → Labs: each column has a date and a time box (like blood gases); a new column starts with now. Older columns written as "dd/mm" get their date automatically.
- Jaundice Last TSB takes the date and time of the newest lab TSB; "set the TSB time" shows only when the lab column has no time.

## Update 135 (sw v159)
- Gas "Action taken" box fills the column (wider and taller); every line gets a bullet.
- POCUS lung ultrasound in Today back to the previous layout (full score sheet).

## Update 136 (sw v160)
- **Unit today ⚑** button in the top bar: one card per baby (unstable first, then most flags) with what needs attention – status, positive cultures, cultures ≥ 36 h without result, antibiotic day ≥ 7, UVC ≥ 7 d / UAC ≥ 5 d, extravasation, low / high glucose in the last 24 h, TSB near exchange or above phototherapy without phototherapy, ventilated without a gas in 12 h, NPO days, weight not updated, weight change > 10 % (recheck doses), ROP / newborn screening due, pending investigations, open tasks. Tap a card to open the baby.
- **Discharge summary** (Handover): built automatically from the recorded data – identity, diagnoses, antenatal & birth, referring hospital, readmission, course by system from the logs (respiratory, cardiovascular, fluids/growth, surgery, infection, neurology, jaundice, lines, transfusions, screening / ROP), medications at discharge, pending / follow-up. Editable before saving; PDF and Copy.

## Update 137 (sw v161)
- **Maternal investigations → HVS (GBS)** is now three parts: **HVS (GBS) – status** · **GBS antibiotic prophylaxis – status** (Adequate ≥ 4 h before birth / Inadequate < 4 h / Not given / Not indicated / Unknown) · **Antibiotic courses for GBS** list (+ GBS antibiotic course: antibiotic, started date, dose / doses / duration). The old single antibiotic + date boxes are moved into the list automatically. Shown in the handover, work plan and discharge summary.
- **PRBC transfusion (preterm)** shows both TOP trial thresholds from the unit table, Hb g/L (with / without respiratory support):
  - Restrictive: day 1–7 110 / 100 · day 8–14 100 / 85 · day 15 on 85 / 80
  - Liberal: day 1–7 130 / 120 · day 8–14 125 / 110 · day 15 on 110 / 100
  - Result: below restrictive → "Indicated – 15 ml/kg" (red); between the two → "Below liberal threshold only – clinical decision" (amber); otherwise "Not indicated". Handover and work plan show both thresholds.
- **Diagnostics → Imaging**: report / findings box is bullet points (one finding per line); the latest X-ray under CXR in Today shows as bullets too.
- **Daily round (work plan sheets) prints on A4 landscape** (scaled from the A3 layout, one page per census / baby). Saved round files also print A4. A normal Print after a round print no longer keeps the round page settings.

### Files in this version
index.html · sw.js (nicu-duty-v161) · manifest.webmanifest · README-v2.md

## Update 138 (sw v162) – Daily round really prints on A4
- v161 shrank the A3 sheet with CSS settings that iPad / iPhone Safari ignore, so the round still printed at A3 size there. Now each sheet sits in a fixed A4 page box and is scaled inside it – no browser setting needed.
  - **Computer (Chrome / Edge / Safari on Mac):** one A4 **landscape** page per census sheet and per baby.
  - **iPad / iPhone** (they can only print portrait): one A4 **portrait** page per sheet, with the sheet turned sideways to fill the page.
- **Save file** (Daily round) now prints too – before, its print layout hid the sheets and the page came out blank. The file picks landscape or portrait for the device that opens it.
- The button reads **Print A4**, so you can see the new version is loaded.

### Files in this version
index.html · sw.js (nicu-duty-v162) · manifest.webmanifest · README-v2.md

## Update 139 (sw v163) – Daily round: new census columns, colour-coded baby page, 3 days of labs
**Unit census** (one row per baby):
1. Bed · **Name, diagnosis & problem list**
2. **PND · CGA · weight** – current weight, change from the previous weight (green ↑ / red ↓) and **% from birth weight** when the baby is below BW
3. **Respiratory** – current support (iNO, surfactant), then the **last 2 blood gases as small blocks** (time · type, pH, pCO₂, pO₂, HCO₃, BE, lactate)
4. **Cardiovascular** – last BP, inotropes (if any), cardiovascular medicines, PDA treatment (if on one)
5. **Fluids · abdomen · renal** – total intake, IVF (ml/kg/d + type), feeds (ml/kg/d, frequency, milk, route) or **NPO – day n** in red, UOP, abdomen if not soft
6. **Last investigations** – the latest lab result, grouped (CBC & infection, RFT & electrolytes, LFT & bone …)
7. **Status & plan**

**Baby page**: each block has its system colour (patient teal, respiratory blue, cardiovascular berry, CNS violet, infection olive, fluids cyan, abdomen orange, investigations green-teal, medications green, plan indigo). Investigations show **every lab result from today and the previous 2 days** (newest first, "Today / Yesterday / date"); if none, the last result. PDA treatment also shows under PDA / ECHO.

### Files in this version
index.html · sw.js (nicu-duty-v163) · manifest.webmanifest · README-v2.md

## Update 140 (sw v164) – lists in automatic boxes on the left (Safari)
- On Safari (Mac / iPad) the **Diagnosis & current problems** box in Background → Patient showed the bullets on the left but the text centred in the middle. Safari did not always re-check the style rule "centre unless the box holds a list" after the box was filled in.
- The app now decides itself, every time an automatic box changes: a single value (PND, GIR, calories, centile…) is centred; lists, headings, chips and buttons are aligned left. Same on every browser.

### Files in this version
index.html · sw.js (nicu-duty-v164) · manifest.webmanifest · README-v2.md

## Update 141 (sw v165) – final check
- Full check of v161–v164 on computer, iPad and phone: every tab, work plan, Unit today, Daily round (print and saved file), handover, discharge summary, print / PDF and back-dated sheets – no errors.
- GBS antibiotic prophylaxis – status: shorter choices so they fit on a phone – "Adequate (≥ 4 h before birth)", "Inadequate (< 4 h before birth)". Values already saved are unchanged.

### Summary of today's versions (v161–v165)
- Maternal investigations: HVS (GBS) – status · GBS antibiotic prophylaxis – status · Antibiotic courses for GBS (list).
- PRBC transfusion (preterm): TOP restrictive and liberal thresholds from the unit table (restrictive 11/10 · 10/8.5 · 8.5/8; liberal 13/12 · 12.5/11 · 11/10 g/dL, with / without respiratory support).
- Diagnostics → Imaging: findings as bullet points.
- Daily round: A4 (landscape on computer, portrait-sideways on iPad / iPhone); new census columns; colour-coded baby pages; labs from today + previous 2 days.
- Automatic boxes: lists aligned left on Safari.

### Files in this version
index.html · sw.js (nicu-duty-v165) · manifest.webmanifest · README-v2.md

## Update 142 (sw v166) – Daily round: clearer labels and section headers
- Every box label on the baby page (SEX, DATE OF BIRTH, pH, pCO2, TFI, FEED TYPE, DATE / TIME…) now uses the same size, weight and colour as the RA / LFNC / HFNC ticks: 10 pt, bold, near-black. Long labels wrap onto a second line rather than being cut off.
- Section headers (PATIENT, RESPIRATORY, CARDIOVASCULAR, CNS, INFECTION · LINES, FLUIDS · RENAL · FEEDS, ABDOMEN, INVESTIGATIONS, MEDICATIONS, PLAN) are now a full-width band in the section's colour with 14 pt white bold text. The small corner tag is gone, and block borders are slightly thicker.
- Unit census: the column headers are bigger (12 pt). Small labels inside the cells (PND, CGA, BGA values, lab groups) are bigger and dark.
- Same look on screen, in Print A4, and in the saved round file. Still one A4 page per sheet.

### Files in this version
index.html · sw.js (nicu-duty-v166) · manifest.webmanifest · README-v2.md

## Update 143 (sw v167)
- Daily round: section header bands are slimmer (11.5 pt text, almost no padding), so the boxes get the space back. Same colours, still full width.

### Files in this version
index.html · sw.js (nicu-duty-v167) · manifest.webmanifest · README-v2.md

## Update 144 (sw v168)
- Daily round – Unit census: the room badge (e.g. ROOM 12) now fits inside the BED column and no longer covers the baby's name and diagnoses. The BED column is a little wider and the badge text is smaller and centred.
- Baby page: the room badge in the header has a maximum width, so it cannot push into the name box.

### Files in this version
index.html · sw.js (nicu-duty-v168) · manifest.webmanifest · README-v2.md

## Update 145 (sw v169) – Daily round: full box check
Checked with 4 test babies that have every box filled (long names, 8–12 diagnoses, 2 gases, 3 lab days, 6 antibiotics / cultures, 3 lines, 6 tasks, long notes). Each box was tested for text that is cut off or covers another box.
- **Unit census:** rows no longer grow past the page. Before, a baby with a long problem list pushed the 4th row off the A4 page. Each cell now has a fixed height, and its text gets smaller to fit.
- **Infection · Lines (baby page):** the infection list was cut off when there were several cultures and antibiotics. The box is a little taller (taken from Respiratory), the list uses 2 columns, and the label is shorter: "INFECTION · CULTURES · ANTIBIOTIC DAY".
- **Baby name (page header):** long names were cut off at the right. The box is wider and the name gets smaller to fit.
- Result: 0 boxes cut off or overlapping on the census and all 4 baby pages.

### Files in this version
index.html · sw.js (nicu-duty-v169) · manifest.webmanifest · README-v2.md

## Update 146 (sw v170) – change boxes on demand, cleaner diagnosis
- **Change boxes are hidden until needed.** Respiratory support, IV fluids and Feeds show a small **✎ Change support / Change fluids / Change feeds** button; every medication (antibiotics, other medications, cardiovascular medications, referring-hospital medications) shows **✎ Change / DC** at the end of its dose line. Press it to open the box (time is set to *now* when it opens); press again to close. After **Change** or **DC** the box closes by itself.
- **Diagnosis & Current problems:** the date / PND tag (e.g. "30/11 · PND 25") is no longer shown beside each line. Other bullet boxes keep it.
- **Background → Patient:** the **Edit** button under Diagnosis is removed – tap the diagnosis box itself to go to Today → Dx and edit.
- **Blood pressure:** the large "BP reference tables (EPIQ 2022)" box is now a small **BP ranges** link beside "+ BP reading" (tap to open the tables). Each reading's normal range is unchanged.

### Files in this version
index.html · sw.js (nicu-duty-v170) · manifest.webmanifest · README-v2.md

## Update 147 (sw v171) – full check of every box and button
Checked with 5 demo babies on computer, iPad and phone sizes: every tab of every baby, 460 button presses, back-dated sheets, Unit today, work plan, Daily round and discharge summary – no errors.
Fixed:
- **Phone:** Stat medication row (drug box squashed, dose / unit overlapping), inotrope "Change time / New dose" overlapping, cooling temperature-change row (temperature cut off), transfusion unit box cut off, anticonvulsant drug name cut off under Medications → From other sections.
- **Phone / iPad:** the Name box takes the whole line so long names are not cut off.
- **Labs table:** your own extra test rows (e.g. Ferritin) – the × no longer covers the name.
- **Tables (labs, gases, Sarnat, Thompson, echo):** words that are too long for the column get slightly smaller instead of being cut off. Long Sarnat choices show a shorter text in the box (e.g. "Mod – Small pupils, brady / periodic breathing"); the full wording is still saved and used in the handover.
- **Cultures:** the status always follows the Organism box. Before, a culture with a result could still show "result? review antibiotics" in Unit today (e.g. after receiving a file). **Unit today** now flags a positive culture only in the 7 days after its result, so a positive from weeks ago no longer appears every day.

### Demo
`NICU-5-babies-demo.html` – open it in Safari / Chrome. It uses its own storage, so your real babies are not touched. Do not upload it to GitHub.
1. Baby of Huda Saleh – TEST, 35+2 wk, day 10: every box and list filled (HIE cooled, PPHN, GBS sepsis, referring hospital, readmission…).
2. Baby of Maryam Al-Enezi, 24+1 wk, **day 100**: BPD on HFNC, treated ROP, 30 days of daily sheets and weights.
3. Baby of Reem Al-Kandari, 39+4 wk, day 1: HIE on cooling, Sarnat / Thompson, cooling check.
4. Baby of Lulwa Al-Hajri (twin 1), 30+3 wk, day 27: growing preterm.
5. Baby of Sara Al-Fadhli, 36+1 wk, day 4: jaundice on phototherapy, EOS rule-out.

### Files in this version
index.html · sw.js (nicu-duty-v171) · manifest.webmanifest · README-v2.md

## Update 148 (sw v172)
- Maternal investigations: new **HVS (GBS) – date** box (date only) next to HVS (GBS) – status. The date shows in the handover, e.g. "HVS GBS positive (18/11)".
- Daily round: the coloured section headers (PATIENT, RESPIRATORY, CARDIOVASCULAR…) now cover only the word, not the whole width.
- Demo file updated (no "see notes" placeholder text).

### Files in this version
index.html · sw.js (nicu-duty-v172) · manifest.webmanifest · README-v2.md

## Update 149 (sw v173) – each Today system shows its own investigations
- **Tabs in this order:** Background · Today · History · Diagnostics · Handover (the file still opens on Today).
- **Each Today system shows its own investigations – the last 2 entries – and you can type new results there.** It is the same data as Diagnostics: a result typed in Today appears in Diagnostics and the other way round. "All in Diagnostics" opens the full table.
  - **Respiratory:** blood gas table with the last 2 gases (+ New gas, OI / OSI, anion gap and Action taken as before) and the POCUS lung ultrasound score (last 2, + New score).
  - **Cardiovascular:** TnECHO forms – PDA form under PDA, haemodynamic and PPHN forms under Echo (folded, last 2 exams, + New exam) – and a **Troponin & BNP / NT-proBNP** table (last 2).
  - **Fluids & nutrition:** **Urine output & fluid balance**, losses and GI loss replacement moved here from Abdomen, plus an **Electrolytes & renal function** table (Na, K, urea, Cr, Ca, iCa, Mg, PO₄ – last 2) and the latest electrolytes box.
  - **Neuro:** Head US, MRI, CT, EEG and nerve conduction – last 2 of each type, with + Head US / + MRI / + CT / + EEG / + Nerve conduction buttons. They are rows of Diagnostics → Imaging (EEG and Nerve conduction / EMG added as imaging types). The Bedside cranial US notes box stays.
  - **Last labs** (new Today section before Plan): the rest of the lab table – blood count & infection, coagulation, liver & bone, CSF, special tests – last 2 dates.
  - A lab table in Today shows the last 2 dates that have a value in its rows, plus the newest date column when it is still empty or from today, so today's results can be typed in. A new date or gas added in Today is added to Diagnostics too.
- **Diagnostics → Lung ultrasound** (new section): all lung ultrasound scores.
- **Surgical notes: several operations / procedures.** Each row: operation / procedure, date, **post-op day (POD)** worked out automatically, surgeon / team. **+ Operation / procedure** adds another. The operation typed before (on any daily sheet) is moved into the list automatically. Today → Dx shows every operation with its POD; work plan, handover and discharge summary list them all.
- **ROP – result for each eye:** Right eye finding + action, Left eye finding + action, then Action date (when treated), **Follow-up after (weeks)** and **Next exam**. An earlier single finding / action is kept and shown as "earlier entry". Handover, work plan and the ROP log show both eyes.
- **Feeds – route:** new options **Cup feeds** and **Teat feeds**.
- The "Abdomen & renal" section is now called **Abdomen** (urine output and renal results are now in Fluids & nutrition). Urine output and loss changes are recorded in History → Fluids & nutrition.
- Print / PDF: the Today copies of tables are not printed twice – they print once from Diagnostics.

### Files in this version
index.html · sw.js (nicu-duty-v173) · manifest.webmanifest · README-v2.md

## Update 150 (sw v174)
- **Blood glucose in the electrolytes table:** Fluids → "Electrolytes, blood glucose & renal function" (and Diagnostics → Labs) has a **Blood glucose** row under K. A glucose typed there is also added to the **Blood glucose** list below (marked "from lab"), which stays as before. The "Latest electrolytes" box shows glucose too.
- **Cooling only when relevant:** the cooling eligibility check, the HIE & cooling boxes, neuromonitoring and the Sarnat / Thompson tables now appear only when Diagnosis / Current problems mention **HIE, hypoxic-ischaemic encephalopathy, perinatal asphyxia, cooling or therapeutic hypothermia**, or when the **cord / first-hour gas is bad (pH ≤ 7.15 or BE ≤ −10)** in a baby ≥ 35 wk. They stay visible once cooling or a Sarnat / Thompson exam has been recorded, so nothing entered is hidden. "Hypothermia" on its own (a cold baby) no longer opens them.
- **Investigation tables in Today open only when you press their bar:** blood gases, lung ultrasound, troponin / BNP, electrolytes & renal function, head US / MRI / CT / EEG / nerve conduction and Last labs each show one bar with the number of results and the date of the last one (e.g. "3 gases · last 05/12 5:00 AM"). Press it to open; it stays open for that baby for the rest of the day and is closed again the next day. TnECHO forms were already folded.
- **CSF rows only when needed:** in Today → Last labs and Diagnostics → Labs the CSF rows are hidden until you press **+ CSF** (open for that day), or when a date shown already has a CSF result.

### Files in this version
index.html · sw.js (nicu-duty-v174) · manifest.webmanifest · README-v2.md

## Update 151 (sw v175)
- **Fluids → Electrolytes, blood glucose & renal function** is a box again (as before), no table: **Cr, urea, Na, K and blood glucose** for the last 2 lab dates (Ca, iCa, Mg, PO₄ are added only when they were measured), plus the latest gas (Na, K, glucose, Cl, iCa). **+ New lab date** opens a new column in Diagnostics → Labs with the cursor on Na; **All labs** opens the full table. The Blood glucose list below is unchanged.
- **Respiratory → Blood gases** is the "Last 2 gases" box again (values with ↑ ↓, OI / OSI, Action taken), no table. **+ New gas** opens a new gas column in Diagnostics → Blood gases with the cursor on pH.
- **Fold by themselves when nothing changed in the last 2 days** (today, yesterday or the day before) – the bar keeps a short summary; press it to open or close (your choice is kept for that baby for the day):
  - Respiratory: **Chest X-ray**, **Surfactant**, **Lung ultrasound**.
  - Cardiovascular – everything except Blood pressure: **Inotropes**, **PDA**, **Other cardiovascular medications**, **Echo**, **Troponin & BNP / NT-proBNP** (now shown as boxes, last 2 dates).
  - "Changed" = a box in that part typed in, a dose / exam / X-ray / result dated in those 2 days, or an inotrope / medicine change recorded in History.
- **Neuro: Bedside cranial US box removed.** Cranial US is entered under "Head US, MRI, CT, EEG & nerve conduction". Text already written in the old box still shows ("earlier notes") and stays in the handover.

### Files in this version
index.html · sw.js (nicu-duty-v175) · manifest.webmanifest · README-v2.md

## Update 152 (sw v176) – Daily round: new census columns, read for the round date
- **Census columns:** **R** (room, e.g. R12 – narrower column) · **Diagnosis** · **CGA** · **Resp** · **Cardio** · **Abd-Renal** · **Medications** (new) · **Investigations** · **Plan**. Same data as before under the shorter names.
- **The census is read for the date of the round**, also when nothing was entered for that date yet (a new day copied from yesterday, or an earlier date with no sheet):
  - **CGA:** PND and CGA worked out for that date. The weight shows only when it was measured that date (on a day with entries, an earlier weight shows with its date); no weight is written when nothing was entered for the date.
  - **Resp:** the last respiratory support (from the last sheet that has one), and blood gases from the **last 2 days** only.
  - **Cardio:** last blood pressure (with its date), inotropes, cardiovascular medicines and PDA treatment, also from earlier days.
  - **Abd-Renal:** total intake, IVF (type), feeds (volume, frequency, milk, route) and UOP **for that day**, and under it the **previous day** (if entered). When nothing was entered for the date it says "No entry for dd/mm" and shows the previous day / last entered day.
  - **Medications:** current antibiotics and other medicines with day count (cardiovascular drugs stay in Cardio).
  - **Investigations:** lab results from the **last 2 days** only (newest first).
  - **Plan:** status, pending items and open tasks.
- The baby pages of the Daily round are unchanged.

### Files in this version
index.html · sw.js (nicu-duty-v176) · manifest.webmanifest · README-v2.md

## Update 153 (sw v177) – Daily round: bigger census, 2 babies per A4 page
- **Unit census: each baby takes half an A4 page** (2 babies per page). Each baby has the room (R) on the left and **2 rows of 4 boxes**: Diagnosis · CGA · Resp · Cardio, then Abd-Renal · Medications · Investigations · Plan. Each box has its title on a coloured band. The text is much bigger than before (about 11 pt on paper); a box with a lot of text still makes its text a little smaller to fit.
- **Narrow print margins (4 mm)** for all Daily round pages (census and baby pages), so the sheets print a little larger. On iPad / iPhone the sheets are still turned sideways on a portrait page.
- The baby pages are unchanged.

### Files in this version
index.html · sw.js (nicu-duty-v177) · manifest.webmanifest · README-v2.md

## Update 154 (sw v178) – census text 12 pt or more
- Unit census text is now **about 13 pt on A4** (box titles 12 pt). Labels sit on the same line as their value (e.g. "Total intake: 150 ml/kg/d", "CBC & infection TLC 9 · Hb 110") to save lines; the census title bar is slimmer.
- Each baby's half page is shared between its 2 rows by how much they hold, so a long Resp (2 gases) or a long medicine list gets more room.
- Only a box that is still too full gets slightly smaller text, so nothing is cut off.

### Files in this version
index.html · sw.js (nicu-duty-v178) · manifest.webmanifest · README-v2.md

## Update 155 (sw v179) – Daily round baby pages: 2 A4 pages per baby, full-size text
- Each baby's round sheet now prints on **2 A4 portrait pages** – page 1/2: Patient, Respiratory, Cardiovascular, CNS, Infection · Lines; page 2/2: Fluids · Renal · Feeds, Abdomen, Investigations, Medications, Plan. Both pages carry the room, name and date.
- The pages print at full size (no shrinking to fit A4): **diagnosis 12 pt, values and numbers 11.5 pt**, box labels 8.5 pt.
- Census pages stay A4 landscape (2 babies per page). On a computer (Chrome / Edge) the census prints landscape and the baby pages portrait in the same print. On iPad / iPhone and Mac Safari everything prints portrait and the census page is turned sideways.
- Print margins 4 mm.

### Files in this version
index.html · sw.js (nicu-duty-v179) · manifest.webmanifest · README-v2.md

## Update 156 (sw v180) – Daily round: all text 11 pt, only titles bold
- Baby pages (1/2 and 2/2): every line is **11 pt** – section bands, box titles, values, lists, diagnosis and the support-mode ticks.
- **Titles are bold** (section bands such as RESPIRATORY, and box titles such as SEX, pH, CURRENT MEDICATIONS); **everything you read under them is regular** (not bold). In the support-mode ticks only the ticked mode is bold.
- Shorter box titles so they fit at 11 pt (e.g. GA AT BIRTH, PND, CGA, BGA 1, RESP NOTES, CVS NOTES, FEED TYPE, ROUTE, BS 1–3).
- Investigations: the titles (Date, Hb / WBC / Plt, CRP, Na, K, Ca, Urea / Cr, Bili, Other) are written once on top, with one line per date under them; columns line up.
- The empty space above the first row of every section was removed, and the space was shared out again so nothing has to shrink below 11 pt.
- Census page: titles bold, values regular; sizes unchanged.

### Files in this version
index.html · sw.js (nicu-duty-v180) · manifest.webmanifest · README-v2.md

## Update 157 (sw v183) – Daily round: baby pages in landscape
- Each baby's 2 pages now print **A4 landscape**, like the census, with **2 columns** on each page:
  - Page 1: Patient and Respiratory on the left; Cardiovascular, CNS and Infection · Lines on the right.
  - Page 2: Fluids · Renal · Feeds and Abdomen on the left; Investigations, Medications and Plan on the right.
- Text stays 11 pt (titles bold, the rest regular). Nothing has to shrink.
- Status (STABLE / WATCH / CRITICAL) stays on one line and no longer falls onto the line under the header.
- The date box shows only "DATE" (no 1/2 or 2/2).
- Every page of the Daily round is now landscape. On a computer (Chrome / Edge) all pages print landscape. On iPad / iPhone and Mac Safari they print on portrait paper turned sideways, as before.

### Files in this version
index.html · sw.js (nicu-duty-v183) · manifest.webmanifest · README-v2.md

## Update 158 (sw v184) – Daily round: 2 lab rows, bigger action box
- Investigations on the baby page show the **2 latest** lab dates only (2 rows), and the **Action taken on results** box is about twice as tall to write in.

### Files in this version
index.html · sw.js (nicu-duty-v184) · manifest.webmanifest · README-v2.md

## Update 159 (sw v185) – Daily round: bigger room box
- Census: the R (room) column is wider and the room number is larger, so numbers like R12 or R24 stay on one line.
- Baby pages: the room box at the top left is wider (it no longer cuts long rooms such as "ROOM 24").

### Files in this version
index.html · sw.js (nicu-duty-v185) · manifest.webmanifest · README-v2.md

## Update 160 (sw v186) – Daily round: same page size on screen
- On screen (in the app and in the saved file) every page of the Daily round is now shown at the same size, the A4 size it prints at. Before, the census looked bigger (it is drawn at A3 and only shrunk when printing).
- Printing is unchanged: every page prints A4 landscape.
- Saved file on iPad: the baby pages no longer show turned sideways on screen.

### Files in this version
index.html · sw.js (nicu-duty-v186) · manifest.webmanifest · README-v2.md

## Update 161 (sw v187) – Daily round: nothing spills onto the next page
- Each printed sheet is now a little smaller (279 × 192 mm) and the page margin is 8 mm, so every sheet fits on one A4 page even when the browser adds its own margins. Before, the bottom of a sheet could run onto the next page.
- Safari (Mac Dock app, iPad, iPhone) now always prints the safe way: A4 portrait paper with each sheet turned sideways. Chrome / Edge print A4 landscape.
- The saved file (Save file) uses the same sizes.
- Text on the baby pages prints at about 10.5 pt (was 11 pt) because of the safety margin.
- When printing from Safari, choose A4 paper, Scale 100 %, and switch off "Print headers and footers".

### Files in this version
index.html · sw.js (nicu-duty-v187) · manifest.webmanifest · README-v2.md

## Update 162 (sw v188) – Boxes and lines lined up across the whole app
- On every line of boxes, the titles now start at the same height and the boxes start at the same height, even when one title is longer, one box is a calculated box or a bigger note box. Checked on Background, Today, History, Diagnostics and Handover at Mac and iPad sizes (portrait and landscape): 23 uneven lines before, 0 after.
  - Examples: Maternal illnesses, Fluids totals (GIR, glucose, calories), Urine output / Fluid balance, Abdomen examination, Admission, Maternal investigations.
  - Calculated boxes on the same line now have the same height.
- Newborn examination: the items are 3 per line (2 on a small screen) instead of one long column. An item marked Abnormal takes its own full line with its Findings box beside it.
- Inotropes: the Change and DC buttons are the same height as the boxes and line up with them.
- Operations list: the Post-op day title is now "POD", so it no longer breaks onto 2 lines.
- Current medications: the dose box for an inotrope listed there is no longer stretched across the whole line.
- Printing and the Daily round are unchanged.

### Files in this version
index.html · sw.js (nicu-duty-v188) · manifest.webmanifest · README-v2.md

## Update 163 (sw v189) – Discharge summary full width
- Found while testing a full demo case (every button pressed, all worked): the Discharge summary window was squeezed to a narrow 440 px box. It now uses the full width (up to 980 px), so the summary is easier to read and check.

### Files in this version
index.html · sw.js (nicu-duty-v189) · manifest.webmanifest · README-v2.md

## Update 164 (sw v190) – Final check: every button and page tested
- Tested with a full demo case and 3 babies: 494 buttons pressed one by one in every view (Background, Today, History, Diagnostics, Handover, work plan, Daily round, unit list, dialogs) – no errors; 42 end-to-end checks pass (handover copy, Daily round print and saved file in Chrome and Safari mode, work plan, baby file print and PDF, discharge summary, Send / Receive, add / delete baby, floor filter, back-dating, outcome, 4 screen sizes).
- Fixed – viewing an earlier date: a baby whose details were typed on a later day showed as "New baby / Location not set". Now the name, room and birth details stay on every date from the date of birth; only later events (outcome, readmission, transfer) are hidden on earlier dates.
- Daily round census: a baby with so much information that the census text would drop below about 9 pt now gets a whole census page (other babies stay 2 per page, in room order).
- Daily round baby page 2/2 – Investigations: a long "Other" list now goes on its own full-width line under that date ("↓ below"), blood glucose is not repeated there (it is in the BS boxes), CSF results are grouped under "CSF:", and the Hb / WBC / Plt column is wider. The "Action taken" box keeps room to write.
- Daily round baby pages: when a section's text does not fit (for example a long Diagnosis & problems list), that section borrows height from its own nearly empty rows, so the text stays readable; every row keeps at least about half of its writing space. Babies whose text already fits look exactly as before.

### Files in this version
index.html · sw.js (nicu-duty-v190) · manifest.webmanifest · README-v2.md

## Update 165 (sw v191) – "Needs attention" page removed
- The **Unit · Today ⚑ … to review** button and its "Unit today – needs attention" page are removed from the top bar. Nothing else changes: all data, work plans, Daily round, handover and prints stay the same.
- If the app was left open on that page, it now opens on the baby file instead.

### Files in this version
index.html · sw.js (nicu-duty-v191) · manifest.webmanifest · README-v2.md

## Update 166 (sw v192) – final review fixes and iPad / Mac polish
- **Work plan print** is now readable: A4 portrait, 10 mm margins, about 10.5 pt text, one card per baby with the severity colour on top, GA / PND / CGA / Weight tiles and a clear label column.
- **Daily round census**: lab names are no longer repeated inside their group (e.g. "CSF: protein … glucose …" instead of "CSF CSF …").
- **Send reminder** now asks for a backup every day (red after 1 day without Send).
- **Back-dating**: a baby born after the chosen date is hidden from the baby list on that date. If no baby was born yet, the page says so and offers "Back to today".
- **Top bar**: the work plan buttons sit in the top row next to the date, so they are always in view; the babies have the whole second row ("+ Baby" stays visible at the right). On iPad portrait the work plans have their own slim row.
- **Boxes**: a drop-down, date or number box that ends up alone on its line keeps one column's width instead of running across the whole page (e.g. PROM, Intrapartum antibiotics, NEC stage, CCHD result).
- The repeat steroid course row shows "Repeat course" in its first box (it was an empty grey box).
- The weight tile shows the weight date in small grey text so the tile stays one line on iPad.
- **Empty form PDF** regenerated on the final layout.

### Files in this version
index.html · sw.js (nicu-duty-v192) · manifest.webmanifest · README-v2.md

## Update 167 (sw v193) – Daily round print / PDF on Safari, Save PDF, handover fixes
- **Daily round print (Safari on Mac)**: the page had 8 mm margins, so Safari added its header and footer lines (title, date, web address) and pushed every sheet onto two pages (42 pages instead of 21). The round now prints with **no page margin** – Safari and Chrome add no header or footer, whatever the print window says – and every sheet carries its own 9 mm white border. One sheet = one A4 page.
- **Mac Safari 18.2 and newer** prints the round **landscape**, like Chrome (the preview is no longer turned sideways). iPad / iPhone keep the portrait page with the sheet turned sideways.
- **Save PDF** (was "Save file") on the Daily round: a short guide, then the print window – Mac: **PDF ▾ → Save as PDF**; iPad: **Share → Save to Files**. If the print window cannot open, the app offers the old HTML file instead.
- **Installed app (Mac Dock / iPad Home Screen)**: downloads now send the file itself, so Safari can save it (before, nothing happened). Discharge → *Save to a folder* asks you to confirm the file is in Downloads before *Remove from this device* is allowed; the PDF window offers Share there.
- **Handover (SBAR)**: a note typed on two lines stays in its own bullet (no stray lines); "Labs 04/12 7:00 AM:" is no longer cut at the time; numbers inside words (CG98, q12h, 1st) are no longer half-bold; "20 ml/kg/day" bold as a whole.
- **Discharge summary**: same two-line fix; the PDF window now previews the summary itself (it showed the whole baby file).

### Files in this version
index.html · sw.js (nicu-duty-v193) · manifest.webmanifest · README-v2.md

## Update 168 (sw v194) – Daily round = the unit's paper form
- **Daily round** is now the unit's own A4 form, **one portrait page per baby**, filled from the app (no census page, no landscape, no turned pages):
  - top line B/O · ID · C / S / R (with the status);
  - mother & birth box (age, nationality, blood group, para, PROM, HVS, urine, temp, TLC / Hb / PLT / CRP, antibiotics, steroids, MgSO₄, delivery, CTG, DCC, others), cord & admission gases, Apgar, "Day 1" notes;
  - DOB, date, days, B. Wt / sex, GA, CGA, C. Wt;
  - Diagnosis, Current problem, Imaging (newest first);
  - Resp with the last 6 gases (time, pH … lactate, action), CVS (BP, inotropes, echo, PDA course, BNP, vascular access), ABD, Renal (IV intake, total, output, urea, Cr, Na, K, BS, GIR), TPN/Dex, CNS, Sepsis · antibiotics;
  - lab tables (last 5 dates): TLC, Hb, Plt, retics, CRP, PCT, C/S, swabs, PT, APTT, INR, fibrinogen · blood group, DCT, G6PD, TG · TSB, DSB, Alb, ALT, AST, GGT, ALP, Ca, Mg, PO₄, Vit D, PTH;
  - current and previous medications; plan (open tasks + if/then).
- Empty boxes stay on the page for handwriting. Text shrinks a little only when a box is full (not below about 7 pt); a box that still does not fit says "… more in app".
- **Patient sheet** button on every baby: the same page for that baby only (Print A4 / Save PDF).
- Prints A4 portrait with no page margin (no Safari header / footer lines) on Mac, iPad and Chrome.

### Files in this version
index.html · sw.js (nicu-duty-v194) · manifest.webmanifest · README-v2.md

## Update 169 (sw v195) – Work plan and SBAR handover are one form
- **One S / B / A / R card per baby** is used in both places:
  - the station page (button **Work plan C4 S2** …), now called **Work plan · SBAR**, with all babies of the station by room;
  - each baby's **Handover** tab (with Copy per section, Copy this baby, Copy all shown).
- **S** – current problems (on the station page the GA / PND / CGA / weight tiles and the status pill replace the Baby and Severity lines).
- **B** – birth, diagnosis, antenatal, admission, blood group … (folded on the station page – tap *show*; always printed).
- **A** – every system with its latest values, the last gases and echo, and the **last change** (↻) from the change logs – what the old work plan showed.
- **R** – the **live task list** (tick / add a task), pending results, if / then, parents (✓ Parents updated now).
- Layout: label on the left, values after each other; sub-points and changes on their own lines.
- **Copy SBAR** on the station page copies the SBAR text of every baby of the station (same text as Copy this baby). **Print** prints the same cards on A4 portrait.

### Files in this version
index.html · sw.js (nicu-duty-v195) · manifest.webmanifest · README-v2.md

## Update 170 (sw v196) – Daily round form: more room
- White edge around the page 5 mm (was 9 mm): the form is bigger on the same A4.
- "Day 1" box is now **NICU course** (resuscitation, admission, surfactant, operations, transfusions).
- Diagnosis and Current problem take less room; the left column is narrower.
- Identity rows: **DOB / GA · Date / PND · CGA / Sex · B. Wt / C. Wt**.
- Gases: **4 wider columns** (room to write date and time); action row taller.
- CVS: BNP removed; more room for the echo finding.
- Lab tables: **4 wider date columns**.
- Plan box taller for handwriting.

### Files in this version
index.html · sw.js (nicu-duty-v196) · manifest.webmanifest · README-v2.md

## Update 171 (sw v197) – one place for the form
- The **Daily round** is the one place for the unit form. The separate "Patient sheet" button on the baby page is removed.
- Each page in the Daily round has a small bar with the room and name and a **Print this baby** button (prints only that page; Print A4 still prints the whole station).
- **Daily round** on a baby's page opens the round of that station and scrolls to that baby's page.

### Files in this version
index.html · sw.js (nicu-duty-v197) · manifest.webmanifest · README-v2.md

## Update 172 (sw v198) – mixed feeds
- Feed type has a new choice **Mixed feeds** (e.g. EBM + formula). It opens: **Milk 1** (EBM, EBM + fortifier, donor milk, donor + fortifier, breastfeeding), **Share of milk 1** in % (blank = 50 %), **Milk 2** (preterm formula, term formula, other formula – with its own kcal / carbs from the tin) and **How given** (alternate feeds, mixed in each feed, breastfeeding + formula top-up, formula when EBM runs out).
- The app mixes the calories and carbohydrate of the two milks by their share, so **Calories from feeds**, **Glucose from feeds** and total GIR / kcal stay right; it also shows about how many ml/kg/d of each milk the baby gets.
- The mixed feed is written everywhere the feed appears: Daily round form, SBAR / work plan, discharge summary, change log.
- Demo case: "Baby of Second Demo" (C3 S1) is now on full mixed feeds (EBM + fortifier 60 % + preterm formula 40 %, alternate feeds), room air, caffeine.

### Files in this version
index.html · sw.js (nicu-duty-v198) · manifest.webmanifest · README-v2.md

## Update 173 (sw v199) – Daily round form: bigger text
- Text in the boxes **10 pt** (was 8.5); identity rows 10 pt; headings 12–13 pt; box tags 10 pt.
- Tables: gases 9.5 pt, labs and cord gas 9 pt, TPN 9 pt, row names bold 8–8.5 pt.
- A full box shrinks to **8 pt at the least** (was about 7 pt); if it still does not fit it ends with "… more in app".
- Less text per box to make room: last 3 imaging entries, NICU course up to 4 lines (admission, surfactant, last 2 operations, transfusions), latest echo only, last 2 cultures and swabs; renal shows the lab date once per line; feed type and route on their own lines.
- Box sizes rebalanced (mother box and gases taller, plan 21 mm).

### Files in this version
index.html · sw.js (nicu-duty-v199) · manifest.webmanifest · README-v2.md

## Update 174 (sw v200) – final check before use
- Every button on every page pressed (488 buttons: header, Background, Today, History, Diagnostics, Handover, Work plan · SBAR, Daily round) – no errors. 44 / 44 workflow checks pass.
- Layout checked at Mac (1440) and iPad landscape (1180, 1024) and portrait (820): no sideways scrolling, no cut text, rows aligned; dialogs fit the screen.
- Prints checked in Chrome, Mac Safari, older Safari and iPad mode – all A4, no empty pages:
  Daily round = one page per baby; Print this baby = 1 page; Work plan · SBAR; whole baby file; discharge summary PDF.
- **Whole baby file print (Print / PDF on the baby page): all text 1.4 × larger** (body about 9.5 pt instead of about 6.5 pt; labels about 8 pt). It takes about one page more.

### Files in this version
index.html · sw.js (nicu-duty-v200) · manifest.webmanifest · README-v2.md

## Update 175 (sw v201) – Daily round form: wider Diagnosis column
- Left column (Diagnosis · Current problem · Imaging) is **62 mm wide** (was about 48 mm), so diagnoses wrap less.
- Labs: **3 date columns** (was 4) in both tables, each column wider; culture and swab rows have room for two lines.
- Blood gases: **3 columns** (was 4), wider; the Action row is taller.
- The other boxes (Resp, CVS, ABD, Renal, CNS) are only slightly narrower; text size unchanged (10 pt, never under 8 pt).
- Text that still does not fit is now cut cleanly at a word with "…" (and "… more in app" in the boxes), so nothing runs over the lines on paper. Table numbers are never cut.

### Files in this version
index.html · sw.js (nicu-duty-v201) · manifest.webmanifest · README-v2.md

## Update 176 (sw v202) – Handover: Parents updated only; one SBAR page
- **Handover tab → Status & handover:** only *Illness severity* and *Parents updated* remain. *If / then* and *Other handover notes* are removed.
  A baby that already has text in one of them keeps it (marked "old entry – clear to remove") until you clear it, so nothing is lost; once cleared the box is gone for good.
- **Work plan removed – SBAR kept.** The station page is now **SBAR** (top buttons "SBAR C4 S2"), titled "SBAR handover · C4 S2", with the same Daily round, Copy SBAR and Print buttons. "Back to work plan" is now "Back to SBAR". Saved files are named NICU-SBAR-….

### Files in this version
index.html · sw.js (nicu-duty-v202) · manifest.webmanifest · README-v2.md

## Update 177 (sw v203) – Routes, stoma replacement, ROP procedures, Daily round fitting, SBAR bullets
- **Routes (NG not used):** medicine route list has **Oral** and **OG** as separate choices (no "PO / NG / OG"). A new enteral medicine gets OG, or Oral when the baby feeds by mouth. Older entries now read "Oral / OG" until you pick one.
  Feed route list: Oral · OG · Teat feeds · **OG + teat feeds** · Cup feeds … (old "OG / NG" becomes "OG"). Loss type "NG/OG losses" is now "OG losses"; "NG tube" removed from new lines.
- **Stoma / GI loss replacement:** replace when losses > 20 ml/kg/day; default fluid **0.9% NaCl + KCl 1 ml per 100 ml** (used when no other fluid is chosen); the calculation also shows the KCl volume for the day.
- **ROP:** new **Eye procedures** list (date, eye, procedure, notes – e.g. drug and dose). ROP notes are a left-aligned bullet list (old one-line notes split at ";"). Procedures show in the SBAR, the discharge summary and the Daily round NICU course.
- **Daily round form:**
  - text that does not fit gets smaller (8 pt, then 7 pt only if needed); the "… more in app" label is gone – a shortened list ends with "…".
  - words are never split over two lines (DCT "Negative" on one line); middle lab table a little wider.
  - Bl. gp shows the **baby's** blood group only.
  - a long name gets smaller so the whole name stays on its line.
  - Previous Med shows drug name + dates so the list fits.
  - every block keeps a fixed height, and the screen preview is the same layout as the paper (Safari included), so what fits on screen fits when printed.
- **SBAR:** in Assessment each system is shown as bullet points, one item per line (meds, lines, ROP, fluids …).

### Files in this version
index.html · sw.js (nicu-duty-v203) · manifest.webmanifest · README-v2.md

## Update 178 (sw v204) – Printing / Save as PDF fixed on the Mac (Safari) for every page
- **Problem:** Safari on the Mac reports "print finished" as soon as its print window opens and draws the pages afterwards. The app undid its print layout at that moment, so Safari printed the screen layout: the Daily round page came out enlarged, cut on the right, with "Plan" pushed to a 2nd page (same risk for the SBAR page and the baby file).
- **Fix:** the print layout of a page is always on while that page is open (Daily round: A4 portrait, no margin; SBAR page: A4 portrait, 10 mm), and the little that must be undone afterwards (e.g. other babies hidden by *Print this baby*, opened SBAR cards, the print copy of the baby file) waits for your next click or key press.
- **Cmd + P / File ▸ Print** now gives the same result as the app's Print buttons on the Daily round, the SBAR page and the baby file.
- Older day sheets: "OG / NG" feed route and "PO / NG / OG" medicine route are cleaned up there too.

### Files in this version
index.html · sw.js (nicu-duty-v204) · manifest.webmanifest · README-v2.md

## Update 179 (sw v205) – Daily round print made independent of timing; version shown; updates arrive at once
- The Daily round sheet now prints at exact A4 size (1:1) whatever happens on the screen while the print window is open: the print size no longer depends on any class set by the app or on the screen zoom, and the screen zoom is never recalculated while printing (Safari measured its print layout and made the page about 7 % too big).
- Tested by imitating Safari: every print path (Print A4, Print this baby, Save PDF, Cmd + P; SBAR page; baby file) gives one A4 page per baby, nothing cut – even when the print state is deliberately broken during printing.
- **App version** is shown on the Daily round title line ("… one A4 page each · app v205") and at the bottom of the SBAR page, to check that an update has arrived.
- **Updates:** the app now always asks GitHub for the newest page (GitHub Pages otherwise lets the browser keep the old page for up to 10 minutes after an upload).

### Files in this version
index.html · sw.js (nicu-duty-v205) · manifest.webmanifest · README-v2.md

## Update 180 (sw v206) – Daily round prints at true A4 size in Safari on the Mac
- **Cause found:** Safari (and the Mac web app) prints every CSS millimetre about 6.7 % too big – a known WebKit bug (bugs.webkit.org 164201: a 100 mm box prints as ~107 mm). The A4 sheet therefore came out ~7 % too large: cut on the right, "Plan" pushed to a 2nd page.
- **Fix:** on Safari / the web app on the Mac only, the Daily round sheet is printed at 15/16 (0.9375) of its size, which Safari's +6.7 % brings back to exactly A4 (5 mm edge, 200 × 287 mm sheet). Chrome, the iPad and the screen view are unchanged.
- Checked by printing on a page 15/16 of A4 (what Safari does): v205 reproduced the cut page; v206 gives one whole page per baby. SBAR page and baby file flow to the page width, so they are not cut.
- App version on the Daily round title line: **app v206**.

### Files in this version
index.html · sw.js (nicu-duty-v206) · manifest.webmanifest · README-v2.md

## Update 181 (sw v207) – Consultations in Today, diagnosis edits kept, special formulas, OGT, ROP dates per eye, Discharged / transferred list
- **Consultations** (GI, genetics, cardiology …) are now a section in **Today** (chip "Consults", before Plan) – specialities added: GI / hepatology (gastroenterology), infectious diseases, pulmonology, immunology / allergy.
- **Diagnosis / Current problems are kept:** they are one list for all days (no longer copied per day), so an edit is never undone by changing day; the automatic first line ("EXTREMELY PRETERM (GA …)") is written once and is no longer put back after you edit or delete it; an emptied problem list stays empty.
- An earlier date left open ("Viewing …" banner) goes back to today after 2 hours without use, so entries are not saved to an old day by mistake.
- **Room air:** only the last blood gas is shown (SBAR and Daily round; the other gas columns stay empty for writing).
- **Feeds:** milk types *Amino-acid based formula*, *Extensively hydrolysed formula*, *Partially hydrolysed (HA) formula*, *Other special formula* (also as the formula part of mixed feeds), each with a box for the formula name (e.g. Neocate LCP) and kcal / carbs from the tin (typical values used until typed).
- **Routes:** OGT instead of OG (feeds: Oral · OGT · Teat feeds · OGT + teat feeds …; medicines: Oral · OGT); saved entries are renamed.
- **Ursodeoxycholic acid (UDCA)** in the medicine suggestions (usually 10 mg/kg/dose q8–12h, max 30 mg/kg/day – unit protocol).
- **ROP – eye procedures:** each procedure has its own **right-eye date** and **left-eye date** (old procedures can be entered with past dates); older entries are converted.
- **Dates** in every date box are shown dd/mm (dd/mm/yy for another year) – no more mm/dd/yyyy.
- **Bilirubin chart follows the gestation:** < 35 wk NICU chart (NICE CG98), ≥ 35 wk AAP 2022, or levels typed by hand. A TSB written in the Diagnostics lab table (date + time, time filled with the time of entry) is used as Last TSB at once.
- **Discharged / transferred list:** *Move to Discharged / transferred* (baby page, or in the Discharge & save file window) takes the baby out of the stations, SBAR and Daily round and keeps the file in its own list (top row button) for 30 days – open it, print the discharge summary, put it back in the active list, or delete it. After 30 days it is removed from the device (save the locked file to keep it longer).

### Files in this version
index.html · sw.js (nicu-duty-v207) · manifest.webmanifest · README-v2.md

## Update 182 (sw v208) – cleaner boxes
- Bullet boxes (maternal history, growth notes, abdomen notes, echo notes, ROP notes …) no longer show the "06/12 · PND 10" date chip beside each line (the date is still kept for History).
- The top-row button for the discharged / transferred list is just **Discharged** (smaller).

### Files in this version
index.html · sw.js (nicu-duty-v208) · manifest.webmanifest · README-v2.md

## Update 183 (sw v209) – final check with long-stay babies (110+ days)
- Tested with a 112-day baby (111 gases, 55 lab days, 40 previous medicines, 330 glucose readings, 85 tasks, hundreds of log entries) and discharged babies (recent and > 30 days): every kind of button on every page pressed – no errors; Daily round, SBAR and baby file print correctly (Safari size included); 44/44 workflow checks.
- **Faster with long stays:** the app opens about twice as fast; boxes are sized all at once.
- **Long lists** (glucose, cultures, imaging, transfusions, previous medicines, consultations, done tasks) show the newest 10 – "Show … earlier" shows the rest. **History** shows the last 2 weeks – "Show … earlier changes" shows all. Nothing is deleted, and the printed baby file always has every entry.
- Discharged babies older than 30 days are removed at start-up as planned.

### Files in this version
index.html · sw.js (nicu-duty-v209) · manifest.webmanifest · README-v2.md
