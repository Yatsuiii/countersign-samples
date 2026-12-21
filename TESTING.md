# Testing Counterfoil

Time needed: about 15 minutes. Sample files: [samples/](samples) (public pack: https://github.com/Yatsuiii/counterfoil-samples, synthetic, safe to share). Expected verdicts: [samples/EXPECTED.md](samples/EXPECTED.md).

## 1. Install

1. Open the install link and install Counterfoil on a Jira + Confluence Cloud site.
2. In a Jira project, open **Project settings > Counterfoil Evidence Policy**. The setup checklist at the top turns green item by item as you do the next steps.

## 2. Set up the spec page

1. Create a Confluence page, for example "Wearable patch firmware spec".
2. Paste the two tables from `samples/spec-template.html` (Acceptance Criteria, and Software change regression limits). The settings page has the same template with a Copy button.
3. In **Counterfoil Evidence Policy**, paste the page link or ID into **Spec page** and save. (A ticket can also use its own spec page: link the Confluence page on the ticket.)

## 3. Put the gate on Done

1. **Project settings > Workflows**, edit the workflow, select the transition into Done.
2. Add the validator **Counterfoil evidence closure gate**. Publish the workflow.
3. Optional: add your account under **Approvers**. Project admins can always sign off.

## 4. Check evidence on a ticket

1. Create a ticket, set Fix Version `2.3` (create the version if needed).
2. Attach every file from `samples/` except `EXPECTED.md` and `spec-template.html`.
3. Open the **Counterfoil Evidence** panel and press **Check all**.
4. Compare with `samples/EXPECTED.md`:
   - `battery_life_v2.3_fail.csv` fails REQ-PWR-01 with row numbers 3 and 6.
   - `ecg_export_v2.3.edf` shows **Output shifted**: traces moved 1000 ms later than the baseline export (limit 20 ms).
   - `vitals_output.csv` shows **Output shifted** on heart rate, case 8.
   - `verification_summary.txt` needs a sign-off.
5. Try to move the ticket to Done. The transition is blocked with the file, the check and the requirement ID.

## 5. Clear it

1. Delete `battery_life_v2.3_fail.csv` from the ticket.
2. For each remaining blocked file, open it in the panel and sign off (for the two shifted outputs choose **Accepted deviation** and write a justification). Sign off with a different account than the one that uploaded the files if separation of duties is on.
3. Press **Check all**. The banner reads **Ready to close**. Move the ticket to Done.
4. The panel shows **Closed on manifest ...** (the frozen evidence manifest).

## 6. Change watch

1. Edit the spec page: change REQ-LAT-02 Max from `250` to `140` and publish.
2. Within a minute the ticket is reopened, labelled `counterfoil-needs-recheck`, and has a comment listing `REQ-LAT-02: latency_ms -inf..250 ms ... -> latency_ms -inf..140 ms`.
3. On the spec page, open **Evidence Impact** in the byline: the ticket is listed as checked against an older version. Open Jira **Project settings > Counterfoil Evidence Policy > Re-check all** (or **Check all** on the ticket). `alarm_latency_v2.3.csv` now fails REQ-LAT-02, and the earlier sign-offs no longer count because the spec changed.
4. Close a passing ticket, then change its Fix Version to `2.4`: it is reopened because its evidence was for 2.3.

## 7. Traceability and Rovo

1. Jira **Apps > Design Control Traceability**: pick the project and Fix Version `2.3`. Each requirement row links ticket, file, SHA-256, verdict, spec version and signer. Press **Export CSV**.
2. In Rovo, open **Counterfoil Evidence Auditor** and ask "Is release 2.3 ready, and what blocks it?" or "Which tickets rely on the old version of this spec page?".

## Recordings (optional)

The **Recordings** view in the panel shows the waveform viewer for EDF/BDF files, the header scrubber (removes patient identifiers in the browser before upload) and engineering sign-off for signal defects.
