# LabTrack – setup guide

LabTrack is an installable web app (PWA) for Android and Windows. Everything — experiments, chips, chamber photos, storage — is saved **only on the device you use it on**. It works offline.

## 1. Put it online with GitHub Pages (one time, ~5 minutes)

1. Create a free account at <https://github.com> (skip if you have one).
2. Click **+** (top right) → **New repository**.
   - Name: `labtrack` · Visibility: **Public** (required for free Pages) · click **Create repository**.
   - The app files contain no data — your experiments never leave your devices.
3. On the new repository page click **uploading an existing file**.
4. Unzip `labtrack.zip` and drag **all the files and the `icons` folder** into the page (not the zip itself, and not the outer folder). Click **Commit changes**.
5. Go to **Settings → Pages**. Under *Build and deployment* choose **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)** → **Save**.
6. After ~1 minute the address appears at the top of that page, e.g.
   `https://YOUR-USERNAME.github.io/labtrack/`

## 2. Install it

**Android (Chrome)**
Open the address → menu **⋮** → **Add to Home screen** → **Install**. LabTrack now appears as an app.

**Windows (Chrome or Edge)**
Open the address → click the **install icon** at the right end of the address bar (or menu → *Apps* → *Install LabTrack*). It gets its own window and Start-menu entry.

When the camera is used the first time, allow camera access.

## 3. Sync between phone and PC (Google Drive)

LabTrack can keep all your devices in sync through a hidden LabTrack folder in **your own Google Drive**. It does not appear among your Drive files, and only LabTrack can read it. Each device keeps working offline; changes are sent and received automatically when online. If the same record is changed on two devices, the most recent change wins. Stock quantities are rebuilt from the combined movement history, so additions and removals made on different devices add up.

### One-time setup (about 10 minutes, on the PC)

1. Go to **https://console.cloud.google.com** and sign in with the Google account you want to use.
2. Top bar → project menu → **New project** → name `LabTrack` → **Create**, then select it.
3. Menu ☰ → **APIs & Services** → **Library** → search **Google Drive API** → **Enable**.
4. ☰ → **APIs & Services** → **OAuth consent screen** (may be called **Google Auth Platform**) → **Get started**:
   - App name `LabTrack`, your e-mail → **Next** → Audience **External** → **Next** → contact e-mail → **Next** → agree → **Create**.
   - **Audience** → **Test users** → **Add users** → your Gmail address → **Save** (or click **Publish app** so you don't need test users).
5. **Clients** (or **Credentials** → **Create credentials** → **OAuth client ID**):
   - Application type **Web application**, name `LabTrack`.
   - **Authorized JavaScript origins** → **Add URI** → `https://marcmond.github.io` (no path, no trailing slash).
   - **Create** and copy the **Client ID** (ends with `.apps.googleusercontent.com`).

### On every device

1. LabTrack → **Settings** → **Sync between devices**.
2. Paste the **Client ID** → **Connect Google Drive** → choose your Google account → **Allow**.
   (If Google shows "Google hasn't verified this app", click **Continue** – it is your own app.)
3. The first sync uploads/downloads everything; the cloud icon at the top turns green when done.

The cloud icon at the top shows the state: green = synced, pulsing = syncing, orange with ! = tap to sign in again (Google asks roughly once an hour of use), red = error (tap to retry).

### Backup & manual transfer

You can still export single experiments, expansions or the storage as a **Data file (.json)** and import them on another device (**Settings → Import file**) – useful as a backup.

## Reports

The ⬇ **Export** button (experiment, cell expansion, and Storage / Settings for the inventory) offers two options:

- **Data file (.json)** – for moving data between devices and backups (can be imported back).
- **Report (.pptx)** – a 16:9 PowerPoint presentation with all the information (chip map, conditions, chamber details, medium changes, stainings, consumables, expansion charts and tables, inventory) and optionally the photos – cropped photos appear cropped. Opens in PowerPoint, Google Slides or Keynote.


## 4. Updating the app

If you receive new app files, upload **all** of them to the same GitHub repository (overwrite). Your data is not affected.

GitHub Pages can take a few minutes to publish. After that, when you open LabTrack (or bring it back to the foreground) a bar appears: **"A new version of LabTrack is available – Update"**. Tap **Update** and the app reloads with the new version. If you tap ×, the update is installed the next time the app is fully closed and reopened. You can also use **Settings → Check for updates**, and see the installed version there.

## Quick reference

| Where | What |
|---|---|
| Experiments list | Active / Finished / All; **New experiment** numbers automatically (#01, #02…) and asks for the **Model** (8 defaults, or *+ New model…*) |
| Experiment page | Title, status, seeding date (→ automatic Day N), protocol, notes, **cell count** (dilution factor + any number of counts → total = average × dilution factor × 10⁴). Chips seeded is counted automatically |
| Conditions | List of conditions for the experiment. Each chip has a condition, and **each chamber can override it** (Add chip → *Different condition per chamber*, ✎ Edit chip, or the Condition field on the chamber page). For **Lung-COPD** each condition has CSE yes/no and one or more drugs |
| Drugs (COPD) | Name + dilution as ratio 1:X or stock → final concentration (M…pM, mg/mL…ng/mL, %, ×) |
| Add chip | Adds one or more chips named A, B, C… (AA after Z), each with chambers 1–3 and a condition. ✎ to edit or delete a chip |
| Medium change (COPD) | Enter 1–2 CSE readings and 1–2 blank readings → absorbance = average(CSE) − average(blank) → CSE fraction = 0.07 / absorbance. Per condition (non-failed chambers × 1/3 of the volume per chip – 1 mL – editable) shows CSE, each drug (from its dilution) and base medium (the rest), plus the base-medium recipe scaled to the volume needed |
| Staining | Chambers to stain (default = non-failed chambers), 100 µL each (+ optional extra %). Calculates blocking (Goat Serum 5 %, Tween-20 0.1 %, PBS), primary and secondary solutions (Goat Serum 0.5 %, up to 3 antibodies from Storage category *Antibodies*, PBS). Can deduct antibody volumes from Storage (items with unit µL or mL). Imaging table (405/477/545/637 nm: marker, laser %, exposure ms) can be filled later |
| Library | Every staining's antibody panel (antibodies, dilutions, markers, volume) and every drug (name + dilution) is saved automatically. **New staining → Repeat a saved antibody panel** fills the form; **Drugs → Reuse** adds saved drugs or copies drugs + conditions from an earlier experiment; **New drug → Start from a saved drug**. Manage in **Settings → Library** |
| Projects | **Projects** tab: a project has phases, each phase has objectives. Add experiments and assign each to a phase and one or more objectives (also from the experiment page: **+ Project**). The project page shows an overview table per phase & objective (tap a row for details), statistics (experiments, chips, chambers, good / check / failed %, failure reasons, cells, medium changes, stainings), results per condition and the chip–condition pairings (by experiment or by condition). Tap a chamber in the pairings to change its status / condition, or a chip to change its conditions – the change is saved in the experiment. ⬇ Export: PowerPoint report, **For AI (.md)** (the whole project as structured text for ChatGPT / Claude / Copilot) or a .csv table (one row per chamber) |
| Chamber status | **Good** – everything fine, use in analysis · **Check** – not everything is fine: record what is wrong and decide *Use in analysis*, *Backup* or *To decide* · **Failed** – lost (reason + day) |
| Cell expansion (tab) | **New expansion**: cell type, lot, cells in vial, seeding efficiency %, viability %, number of flasks, flask type, starting passage, seeding date/time. Each flask has daily photos (Day = days since that passage was seeded) |
| Split / passage | Harvest date/time, total harvested, frozen, used (0), thrown away (0), optional viability at harvest, number of new flasks. Remaining cells are split equally (editable per flask – must add up). 0 flasks finishes the expansion. **Undo last split** available |
| Expansion statistics | Per passage and overall, **raw** and **corrected**: N₀, fold expansion, population doublings, doubling time (h), growth rate μ (/day), cumulative PD, mean DT, seeding/harvest density (cells/cm²), theoretical yield, totals frozen/used/discarded. Corrected N₀ = seeded × seeding efficiency × viability (vial viability for the first passage, viability at harvest for later ones, if entered) |
| Chamber (tap a tile) | Status **Good / Check / Failed** (Check asks what is wrong and the decision, Failed asks reason + day), notes, **Take photo** for the selected day (−/+ to change day), timeline. ‹ › jump to previous/next chamber |
| Photos by day | Compare all chambers of one day side by side |
| Photo viewer | Swipe/arrow between photos, **zoom** (pinch, double-tap, mouse wheel, +/−) and pan, **crop & rotate** (✂: 90° left/right, *Straighten* ±45°, Square / Whole photo / Reset; *Crop to this view* while zoomed), **adjust** (sliders icon: saturation with one-tap **B/W**, brightness, contrast, sharpen – for this photo or all photos of that day; *Black & white* / *Restore colour* for all photos of the experiment), change day, delete. The original photo is always kept |
| Storage | Search, category filter, **Low stock** / **Expiring** (≤30 days) filters. − / + ask for a quantity pre-filled with the last one used; removals can be linked to an experiment |
| Item page | All details, minimum for low-stock alert, **Set count** for stocktakes, full history |

Photos are reduced to 1024 px JPEG (~100 KB each).
