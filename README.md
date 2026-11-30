# MPCDSR Dashboard (PWA)

Installable, mobile-friendly web app. Hosted free on GitHub Pages.

## Files (upload all of them, keep the folder structure)
- `index.html` - the dashboard
- `manifest.webmanifest` - app name, colours, icons
- `sw.js` - service worker (offline app shell)
- `icons/` - app icons
- `.nojekyll` - optional

## Publish
1. New **Public** repository on github.com (e.g. `mpcdsr-dashboard`).
2. **Add file > Upload files**, drag in everything above (include the `icons` folder), **Commit**.
3. **Settings > Pages > Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
4. Open `https://<your-username>.github.io/mpcdsr-dashboard/` after a minute or two.

## Install on a phone
- **Android (Chrome):** tap **Install app** (or menu > Install app / Add to Home screen).
- **iPhone/iPad (Safari):** Share button > **Add to Home Screen**.
- **Desktop Chrome/Edge:** install icon in the address bar.

## Updating
Replace `index.html` and commit. Installed apps pick up the new version the next time they open online. **Every release: bump `VERSION` in `sw.js` (e.g. `mpcdsr-v32`)** - installed apps detect a new version by a change in `sw.js`, which triggers the in-app update card below.

## Notes
- PWAs need HTTPS; GitHub Pages provides it. Opening the file directly from disk will not install.
- Cloud records and login still call your Google Apps Script (deploy it with access "Anyone"). These calls are never cached, so records need a connection; the app shell itself opens offline.

## Facility logins (SNCU / NBSU and all facilities)
- Facility logins are **built into the page** (`FACILITY_ACCESS` in `index.html`), like the block logins. There is no logins file to load.
- A facility officer opens the dashboard, picks their district, then their facility (SNCU/NBSU in the second list; only CHC, SDH, DHH and MCH in the Facility type list, shown with the facility code) and enters the facility's passcode.
- Facility logins work on **MDR and CDR**: they see/add/edit the records whose *Name of facility* is their facility, and can save them to the cloud (other facilities' and blocks' records are never touched). Every death entered is an institution death: *Place of death* is fixed to **Health Facilities** (MDR) or **Public facility** (CDR), and the facility name is fixed to the login's facility. They cannot delete cloud records.
- Each entry holds the district's cloud passcode encrypted under the facility's passcode (PBKDF2 + AES-GCM). No passcode or hash of it is stored in the page.
- Facility master (`FACILITY_MASTER`, from facility.csv) is embedded in `index.html`.
- **If a district passcode changes, or facilities are added/renamed,** the entries must be regenerated from the private passcode list and the new district passcodes, and `index.html` republished.

## Passcode lists (private)
`facility_passcodes.zip` (kept OUTSIDE this repo) holds one passcode per facility; give each facility only its own. Never upload the passcode CSVs to GitHub.

## Deleting records
- **📋 Records** lists the records a login can see. Block, district and state logins can delete them (facility logins cannot):
  - **One record:** **🗑 Delete** on its row, or inside **👁 View**.
  - **Several:** tick the boxes (the header box ticks every row shown), or click **☑ Select all N matching** (it follows the search filter), then **🗑 Delete selected (N)**. Changing the filter clears the selection, so nothing hidden is ever deleted.
- Deleting 10 or more records asks you to type `DELETE` as well as confirm. The confirmation lists the count per district / block.
- Scope: block login = own block only; district login = own district; state login = any district.
- Records are removed from the cloud immediately. If a cloud call fails for a district, that district is left unchanged and named in the status line; its records stay in the list so you can retry.
- The bulk **🗑 Delete cloud records** button has been **removed**. Records are deleted from the **Records** panel: one record (👁 view > 🗑 Delete) or several ticked rows (🗑 Delete selected). The script's `delete` action is still used by that panel, so it must stay in `MPCDSR_Code_1.gs`.
- **Only the State (ADMIN) login can delete records.** District, block and facility logins no longer see any delete control (row 🗑, tick boxes, 🗑 Delete selected, or 🗑 in the record popup); they can still view, edit and save records. The script also refuses the `delete` action from any login except ADMIN (redeploy `MPCDSR_Code_1.gs` as a New version for that part).

## Login screen background
The login screen uses a full-screen photo (mother and child at sunset), embedded in `index.html` as the `data:` URL inside `<style id="mp-login-bg">`. To change the picture, replace that `url(data:image/jpeg;base64,...)` value (a JPEG/PNG/WebP data URL works). The photo is only visible on the login screen; it disappears after login.

## Language
A **ଓଡ଼ିଆ / English** button (bottom-left) switches the whole interface; the choice is remembered on the device. Data, district/block/facility names and exported files stay as entered.

## Install badge and Online / Offline status
- A top-left badge cluster appears on the login/cover page: a blue **Install app** badge (hidden once installed or dismissed) and a status pill with a green **Online** dot that turns into a yellow **Offline** dot when the connection drops (checked on the browser's online/offline events and every 15 s with a small request to this site, so Wi-Fi without internet is caught too).
- Chrome/Edge/Android use the native install prompt; iPhone Safari and other browsers show how to install when the badge is tapped.
- After login the same badges move to the bottom-right corner.

## In-app updates
- The app checks for a new version when it opens, when you come back to it, and every 30 minutes.
- If one exists, a card appears at the top: a progress ring with a percentage ("Downloading update..."). At 100% it becomes **Update available** with **Update** and **Later**. Later hides the card until the next check.
- **Update** shows a spinning ring ("Installing update..."), the app restarts by itself, and "✔ Updated to the latest version" appears.
- Nothing is swapped in until the person taps Update, so nobody loses work in the middle of data entry.
- A new version is only offered when `VERSION` in `sw.js` has changed (see Updating above).

## Kobo sub-centre reports (MDR + CDR)
- Submissions of the Kobo form (`mpcdsr_subcentre_report`) are pulled by the Apps Script (`MPCDSR_Code.gs`, see its header for the three Script properties and the one-time `koboSyncAll` / `installKoboTrigger` steps), stored per module and district, and merged into the MDR and CDR records after login/Load latest, together with the SNCU/NBSU-linked CDR deaths. Records already loaded are never duplicated (matched on the Kobo submission id).
- Kobo reports are shown to **state, district and block** logins only; facility, SNCU and NBSU logins never see them (the SNCU/NBSU-linked CDR deaths are unaffected). This is enforced in the dashboard page, not in the Apps Script.
- **Reported by ASHA** and **Reported by Ward member** KPI cards (CDR and MDR Overview) count these records by the form's *Reporter designation*.
- After changing `MPCDSR_Code.gs`: Deploy > Manage deployments > edit > **New version**.

## Kobo sync panel (state / district / block logins)
- A **Kobo sync** card in the cloud-button row, right beside **📋 Records** (MDR and CDR tabs; full width on phones) shows two figures for the tab you are on: **Last sync** (how long ago, and the IST time) and **CDR reports from Kobo** (CDR tab) or **MDR reports from Kobo** (MDR tab); the other module's figure is never shown. **Reported by ASHA** and **Reported by Ward member** are not in this panel: they are the first two cards of the Overview, directly under the heading. The dot is green while the last pull is under 45 minutes old (the trigger runs every 15 minutes), amber if older, grey if no pull has run.
- Scope: state login = all districts; district login = its district; block login = its block only. Facility, SNCU and NBSU logins do not see it.
- It refreshes after each **Load latest** and with **Refresh**.
- Needs the updated `MPCDSR_Code.gs` (read-only action `koboSummary`): Deploy > Manage deployments > edit > **New version**. Until then the panel shows "Status unavailable ... Unknown action".
- **Overview card:** the MDR tab shows **MDR reports from Kobo** and the CDR tab **CDR reports from Kobo**, next to the ASHA / Ward member cards. They follow Overview's month, district and block filters and are already included in Total death.

## Delivery cards follow the filters
- **Total / Institutional / Home deliveries** now follow the **District** and **Month** filters (one month, or the From-To range under Total). They are hidden for a block login or when a **Block** is selected, because the Delivery data has no block column (the monthly chart already did this).

## Delivery data in the cloud
- The state (ADMIN) login chooses the **District/Month-wise Delivery data** workbook as before, then presses **Save Delivery data to cloud** (under the upload box). Only counts per district and month are stored.
- After sign-in every login loads it automatically (and on **Load latest**): the state login gets all districts and the state total; a district login gets only its own district. The server enforces this. Block logins load their district's data but the cards stay hidden for a block (no block column); facility / SNCU / NBSU logins don't load it.
- A file chosen on a device in that session wins over the cloud copy on that device, until it is saved.
- **Saving merges, it does not replace.** New months and districts are added; a district + month already in the cloud is replaced by the new figure (never added to it), so re-saving the same file or an overlapping one cannot double-count. A blank / zero month never overwrites a saved figure. After saving, the message says how many figures were added, updated and already there, and the tab then shows the merged cloud copy. Months are matched by month name (the Delivery file has no year).
- Needs the updated `MPCDSR_Code_1.gs` (new actions `deliveryGet`, `deliverySave`): Deploy > Manage deployments > edit > **New version**.

## Upload / Take picture (record editor)
- In the record editor (✏ Edit), a **📷 Upload / Take picture** button sits right after **✔ Save changes**. It opens a pictures tab: **Take picture** (camera on phones) or **Upload from device**, up to 4 pictures per record (photos of the enquiry form or supporting documents). Click a thumbnail to enlarge; **✖ Remove** drops it.
- Pictures are shrunk to a small JPEG in the browser and uploaded to the cloud when **Save changes** is pressed; each is its own Drive file (`photo__<module>__<district>__<id>.txt`) and the record keeps only the ids, so the records file stays light. A district login can read / write only its own district's pictures (the server enforces it).
- Needs the updated `MPCDSR_Code_1.gs` (actions `photoPut`, `photoGet`, `photoDelete`): Deploy > Manage deployments > edit > **New version**.
- Deleting a record does not delete its picture files (they are just left in the Drive folder).
- Pictures also show in: the **view-only record popup** (thumbnails, click to enlarge), the **📊 Summary** panel (a 📷 count column; **View** opens the enquiry report with the pictures), the **printed enquiry report** (pictures are loaded before the print dialog opens) and the **Excel export** (a Pictures count column; the images themselves are not embedded in the spreadsheet). They are fetched from the cloud on demand, so a cloud sign-in is needed to see them.

## Upload XLSX / PDF (record editor)
- Next to **📷 Upload / Take picture** (right after **✔ Save changes**) there is a **📎 Upload XLSX / PDF** button. It opens a tab to attach Excel (.xlsx / .xls) or PDF files to the record: up to 4 per record, 3 MB each. The type is checked by file extension and file signature (here and again on the server); anything else is refused.
- Files are uploaded to the cloud when **Save changes** is pressed; each is its own Drive file (`file__<module>__<district>__<id>.txt`) and the record keeps only id / name / size. A district login can read / write only its own district's files (the server enforces it). Removing a file or picture is applied only after every upload has succeeded.
- They show in: the editor tab (⬇ Download / ✖ Remove), the **view-only record popup** (📎 Attachments with Download), the **📊 Summary** panel (📎 count column; the enquiry report lists the file names) and the **Excel export** (a Files count column).
- Needs the updated `MPCDSR_Code_1.gs` (actions `filePut`, `fileGet`, `fileDelete`): Deploy > Manage deployments > edit > **New version**. Deleting a record does not delete its files.

## Summary: separate for MDR and CDR, next to Records
- The shared top-level **Summary** tab is gone. Each module now has its own **📊 Summary** button right next to **📋 Records** (MDR tab = MDR enquiry summary only, CDR tab = CDR only). It opens the status KPIs, district-wise status table and the records / enquiry reports table (with View, Print and Export Excel) for that module, under the Records panel; **✖ Close** or the button again hides it.
- It uses the same records the Records panel shows (so state, district and block logins each see their own scope), and refreshes when records change. Records and Summary can be open at the same time.

## Overview tab (state / district / block logins only)
A third tab next to **CDR (Child Deaths)** with the death analysis of the loaded MDR and CDR records. One row per unit below the logged-in level:
- **State** login: every district (districts with no deaths show 0).
- **District** login: every block of the district.
- **Block** login: every facility of the block (deaths with no facility are grouped as "no facility").
**MDR table:** deaths, health facility / home / transit, antenatal / intranatal / post natal / post abortion, high-risk pregnancy, top cause. **CDR table:** deaths, neonatal / infant / child, public facility / private facility / home / in transit, top cause. KPI strip (MDR deaths, CDR deaths, units with deaths, most MDR / CDR deaths), the same **Year, Duration: From / To and Month** filters as the MDR and CDR tabs (applied to both tables; picking a Year narrows From / To to that year, a single Month overrides the range), sortable headers, totals row and Export Excel. Hidden for facility / SNCU / NBSU and offline sessions.

## Compact upload boxes
- The three upload boxes (main workbook, optional second workbook, Delivery data) are smaller: the icon sits beside the text instead of above it, with tighter padding and smaller text. This is CSS only (`.upload-box` in `index.html`), no behaviour changed.

## Trend across months: compare with another year
- The **Trend across months** card (MDR and CDR) has a **Compare with year** dropdown next to **Build trend**. Pick a year and a second chart appears directly **below** the first, for the same metric, District/Block filter and month alignment.
- MDR compares **financial years** (FY 2024-25 = Apr 2024 to Mar 2025, months shown Apr to Mar); CDR compares **calendar years** (Jan to Dec).
- Both charts share the same y-axis scale (starting at 0), so heights can be compared by eye. A line under the lower chart gives both totals and the change (shown when a single Year is selected in the filter above).
- The comparison chart follows the District / Block filters and, when a Month or Duration (From-To) filter is active, shows only those same months of the compared year. It is rebuilt automatically when any filter changes. The Year filter sets the top chart's year.
- Remember to bump `VERSION` in `sw.js` on release (now `mpcdsr-v74`).
