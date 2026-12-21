# Counterfoil sample evidence pack: expected results

All files are synthetic test data made for this pack (recordings: synthetic 4-lead ECG, 500 Hz, 90 s). None is a real device or patient record.

Paste `spec-template.html` (or type the two tables) into the Confluence spec page, link that page to the ticket, attach the files, open **Counterfoil Evidence** on the ticket and press **Check all**.

| File | Check | Expected verdict | Why |
|---|---|---|---|
| battery_life_v2.3_pass.csv | Acceptance criteria | Pass | REQ-PWR-01 and REQ-TMP-03 within limits on all 8 units |
| battery_life_v2.3_fail.csv | Acceptance criteria | Fail (REQ-PWR-01) | rows 3 (21.8 h) and 6 (23.4 h) are under 24 h |
| alarm_latency_v2.3.csv | Acceptance criteria | Pass | 24 trials, all at or under 250 ms (REQ-LAT-02) |
| vitals_output.baseline.csv | Baseline output | Locked (baseline) | reference output of firmware 2.2 |
| vitals_output.csv | Baseline comparison | Output shifted | case_08 heart rate changed by about 10 % (limit 2 %) |
| vitals_output.csv | Acceptance criteria | No criteria | no Acceptance Criteria row applies to this file; sign off or add a row |
| verification_summary.txt | File lock and sign-off | Needs sign-off | Counterfoil cannot read this file type, a second person must sign it off |
| ecg_export_v2.3.baseline.edf | Baseline output | Locked (baseline) | reference export of the old software version |
| ecg_export_v2.3.edf | Baseline comparison | Output shifted | traces moved later by exactly 1000 ms (limit 20 ms) |
| ecg_export_v2.3.edf | Signal check | Pass | lead polarity, Einthoven, flatline, rail clip and header checks pass |

Change-watch demo: after the ticket is closed, edit the spec page (for example change REQ-LAT-02 Max from 250 to 140). The ticket is reopened, labelled `counterfoil-needs-recheck`, and the Evidence Watch comment lists the changed acceptance row. Re-check then fails alarm_latency_v2.3.csv on REQ-LAT-02.
