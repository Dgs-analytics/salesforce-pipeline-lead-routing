# 📋 `LOCAL_ASSEMBLY_GUIDE.md`

**Local assembly and publication procedure for `salesforce-pipeline-lead-routing`.** This document places every repository file in its exact folder, verifies that each file is the current version, creates the `Git` repository from `Git Bash`, publishes it to `GitHub`, and runs a pre-publication audit. It is a single reference document, so it can be followed in any order of sittings.

> 📋 **[EXECUTIVE MEMO]**: *This guide uses only `Git Bash` and `VS Code`. It installs nothing, runs no scripts, and never uses `Miniconda`, `Anaconda Prompt`, or `DBeaver`. Every command is a single line that can be read before it is run. No command in this guide changes a global `Git` setting, so it cannot disturb work in another repository.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Repository Name** | `salesforce-pipeline-lead-routing` |
| **Terminal** | `Git Bash` only |
| **Editor** | `VS Code`, used for viewing and editing text only |
| **Version Control** | `Git`, installed as a standalone application and not integrated into `VS Code` |
| **Package Installs** | None. No `pip install` is required anywhere in this repository. |
| **Files in the Final Repository** | 17 |
| **Files Delivered as Text** | 12, including this guide and the `LICENSE` |
| **Files You Produce** | 5 images in `assets/`. Two process canvases and two dashboard images are delivered as finished images, and the `Schema Builder` screenshot is yours. |
| **Companion Files** | `README.md`, `docs/VALIDATION_TEST_MATRIX.md`, `docs/SALESFORCE_DASHBOARD_VIEW.md`, `docs/FINDINGS_AND_RECOMMENDATIONS.md` |

### Conventions in This Guide

| Convention | Meaning |
|:---|:---|
| A block labelled `Git Bash` | Type or paste each line into `Git Bash`, one line at a time, and press `Enter` |
| `~` | Your home folder. `Git Bash` expands it for you. |
| `Expected output` | What the command should print. A different result means stop and read the Troubleshooting table. |
| `<your-github-username>` | The only value in this guide that you must supply yourself. It appears in section 8 only. |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **Use a new `Git Bash` window for this guide.** Leave any window that is running other work untouched. Every path in this guide is typed in full, so no command depends on which folder another window is in.

---

## 🧭 Assembly Sequence (Vertical)

```text
┌──────────────────────────────────────────────────────────────┐
│  SECTION 1 — PRE-FLIGHT                                      │
│  Confirm Git works and that no repository will be nested     │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 2 — CREATE THE FOLDER TREE                          │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 3 — PLACE THE DOWNLOADED FILES                      │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 4 — VERIFY INVENTORY AND VERSIONS                   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 5 — OPEN IN VS CODE AND CHECK RENDERING             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 6 — INITIALIZE GIT AND COMMIT                       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 7 — ADD THE FOUR ASSETS (AFTER YOU PRODUCE THEM)    │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 8 — PUBLISH TO GITHUB                               │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SECTION 9 — PRE-PUBLICATION AUDIT                           │
└──────────────────────────────────────────────────────────────┘
```

---

## 🗂️ The Final 17-File Repository Index

| # | Path | Type | Origin | Purpose |
|:--|:---|:---|:---|:---|
| 1 | `README.md` | `Markdown` | Delivered, File 1 | Executive summary |
| 2 | `DATA_GLOSSARY.md` | `Markdown` | Delivered, File 2 | Field-level data dictionary |
| 3 | `docs/SANDBOX_BUILD_RUNBOOK.md` | `Markdown` | Delivered, File 3 | Build steps in the `Salesforce Developer Edition` org |
| 4 | `docs/SEMANTIC_TRANSLATION_MAP.md` | `Markdown` | Delivered, File 4 | Skill 1 evidence |
| 5 | `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` | `Markdown` | Delivered, File 5 | Skill 2 evidence and canvas specification written in `Miro` terms |
| 6 | `payloads/web_form_payload_sample.json` | `JSON` | Delivered, File 6 | Raw synthetic payloads and expected outcomes |
| 7 | `payloads/lead_import_batch_01.csv` | `CSV` | Delivered, File 6b | Translated records for the `Data Import Wizard` |
| 8 | `docs/VALIDATION_TEST_MATRIX.md` | `Markdown` | Delivered, File 7 | 47 test cases and the load procedure |
| 9 | `docs/SALESFORCE_DASHBOARD_VIEW.md` | `Markdown` | Delivered, File 8 | Reporting layer specification and build record |
| 10 | `docs/LOCAL_ASSEMBLY_GUIDE.md` | `Markdown` | Delivered, File 9 (this file) | Local assembly and publication |
| 11 | `docs/FINDINGS_AND_RECOMMENDATIONS.md` | `Markdown` | Delivered, File 10 | Computed findings, recommended next steps and a cost frame |
| 12 | `assets/as_is_canvas.png` | `PNG` | **You add** | `As-Is` process canvas, delivered as a finished image drawn from an `SVG` |
| 13 | `assets/to_be_canvas.png` | `PNG` | **You add** | `To-Be` process canvas, delivered as a finished image drawn from an `SVG` |
| 14 | `assets/schema_builder_relationships.png` | `PNG` | **You produce** | `Schema Builder` screenshot |
| 15 | `assets/salesforce_pipeline_dashboard.png` | `PNG` | **You add** | Full `Salesforce` dashboard, delivered as a finished image joined from view-mode screenshots |
| 16 | `assets/salesforce_pipeline_dashboard_overview.png` | `PNG` | **You add** | Header and four charts of the dashboard, delivered as a finished image for the `README.md` |
| 17 | `LICENSE` | Text | Delivered after the test run | `MIT` licence. The copyright holder is the public identity `Dgs-analytics`. |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Until files 12 to 16 exist, the four images embedded in `README.md` display as broken images on `GitHub`, and the link under the dashboard image is dead. Do not make the repository public before they exist.

### Optional Eighteenth File

| Path | Type | Purpose |
|:---|:---|:---|
| `.gitignore` | Text | A safety net that stops working `CSV` files from being committed by accident. It is outside the 17-file count, and it is optional because `docs/VALIDATION_TEST_MATRIX.md` already tells you to keep working files outside the repository. |

---

## 🌳 The `VS Code` Folder Tree

This is the exact structure to see in the `VS Code` explorer panel when assembly is complete.

```text
salesforce-pipeline-lead-routing/
│
├── README.md
├── DATA_GLOSSARY.md
│
├── docs/
│   ├── AS_IS_TO_BE_GAP_ANALYSIS.md
│   ├── FINDINGS_AND_RECOMMENDATIONS.md
│   ├── LOCAL_ASSEMBLY_GUIDE.md
│   ├── SALESFORCE_DASHBOARD_VIEW.md
│   ├── SANDBOX_BUILD_RUNBOOK.md
│   ├── SEMANTIC_TRANSLATION_MAP.md
│   └── VALIDATION_TEST_MATRIX.md
│
├── payloads/
│   ├── lead_import_batch_01.csv
│   └── web_form_payload_sample.json
│
└── assets/
    ├── as_is_canvas.png
    ├── salesforce_pipeline_dashboard.png
    ├── salesforce_pipeline_dashboard_overview.png
    ├── schema_builder_relationships.png
    └── to_be_canvas.png
```

The explorer lists entries alphabetically within each folder, so the order on screen may differ slightly from the tree above. The set of entries must match exactly.

---

## 1️⃣ Section 1 — Pre-Flight

*Plain-language purpose: confirm that `Git` works, see whose name `Git` will use, and make sure the new repository will not be created inside another one.*

### 1.1 Confirm `Git` Responds

`Git Bash`

```bash
git --version
```

Expected output: a line beginning `git version`. Any version number is acceptable.

### 1.2 Read the Existing Identity (Read-Only)

These two commands only **read** settings. They change nothing.

`Git Bash`

```bash
git config --global --get user.name
git config --global --get user.email
```

| Result | Meaning | Action |
|:---|:---|:---|
| Each command prints a value | An identity is already configured | Nothing more is needed. Skip section 6.2. |
| A command prints nothing | No global identity exists | Set a **local** identity in section 6.2 |

### 1.3 Choose and Check the Parent Folder

This guide places the repository in `~/Documents/portfolio-repos`. If your other repositories live in a different parent folder, use that folder instead, in every command below.

`Git Bash`

```bash
cd ~/Documents
pwd
git rev-parse --is-inside-work-tree
```

Expected output: the path of your `Documents` folder, followed by a message beginning `fatal: not a git repository`. That message is the **correct** result here.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **If the last command prints `true`, stop.** It means the folder is already inside a `Git` repository, and creating a repository there would nest one inside another. Choose a different parent folder and repeat this check until it prints the `fatal` message.

---

## 2️⃣ Section 2 — Create the Folder Tree

`Git Bash`

```bash
mkdir -p ~/Documents/portfolio-repos/salesforce-pipeline-lead-routing/{docs,payloads,assets}
cd ~/Documents/portfolio-repos/salesforce-pipeline-lead-routing
pwd
ls
```

Expected output of `pwd`: a path ending in `/Documents/portfolio-repos/salesforce-pipeline-lead-routing`.

Expected output of `ls`: three entries, `assets`, `docs`, and `payloads`.

| Command Part | Effect |
|:---|:---|
| `mkdir -p` | Creates the folder and any missing parent folders, with no error if one already exists |
| `{docs,payloads,assets}` | Creates the three subfolders in one command |

---

## 3️⃣ Section 3 — Place the Downloaded Files

### 3.1 Find the Downloaded Files

`Git Bash`

```bash
ls -lt ~/Downloads | grep -i -E "README|DATA_GLOSSARY|RUNBOOK|SEMANTIC|GAP_ANALYSIS|VALIDATION|DASHBOARD|FINDINGS|ASSEMBLY|web_form_payload|lead_import"
```

The `-t` option lists the **newest first**.

| What You See | Meaning | Action |
|:---|:---|:---|
| Each file once, with the exact names in the table below | Clean downloads | Continue |
| A name such as `README (1).md` or `README.md.txt` | A repeat download, or `Windows` added an extension | Use the **newest** copy by timestamp, and rename it in section 3.2 |
| Nothing found | The files are not in `Downloads` | Check whether your browser saves elsewhere, or whether a cloud-synced `Downloads` folder is in use, such as `~/OneDrive/Downloads` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **Several files were delivered more than once during the build.** `README.md` was re-presented after each edit, and `docs/SEMANTIC_TRANSLATION_MAP.md` was re-presented after the blank-value rule was added. Only the **latest** card for each file is current. Section 4 proves which version you have.

### 3.2 Copy the Files Into Place

Run from the repository folder. Each line copies one file, so any error identifies the file.

`Git Bash`

```bash
cd ~/Documents/portfolio-repos/salesforce-pipeline-lead-routing
cp ~/Downloads/README.md .
cp ~/Downloads/DATA_GLOSSARY.md .
cp ~/Downloads/SANDBOX_BUILD_RUNBOOK.md docs/
cp ~/Downloads/SEMANTIC_TRANSLATION_MAP.md docs/
cp ~/Downloads/AS_IS_TO_BE_GAP_ANALYSIS.md docs/
cp ~/Downloads/VALIDATION_TEST_MATRIX.md docs/
cp ~/Downloads/SALESFORCE_DASHBOARD_VIEW.md docs/
cp ~/Downloads/FINDINGS_AND_RECOMMENDATIONS.md docs/
cp ~/Downloads/LOCAL_ASSEMBLY_GUIDE.md docs/
cp ~/Downloads/web_form_payload_sample.json payloads/
cp ~/Downloads/lead_import_batch_01.csv payloads/
```

Expected output: nothing, for each line. `cp` prints nothing on success.

| Error | Meaning | Fix |
|:---|:---|:---|
| `No such file or directory` | The download has a different name or location | Return to 3.1 and use the exact name shown, quoting any name that contains a space |
| `cp: omitting directory` | The name matched a folder | Check the name |

If a downloaded file has a repeat-download suffix, copy it **and rename it in the same command**. For example:

`Git Bash`

```bash
cp "$HOME/Downloads/README (1).md" README.md
```

---

## 4️⃣ Section 4 — Verify Inventory and Versions

### 4.1 Inventory Check

`Git Bash`

```bash
find . -type f | sort
find . -type f | wc -l
```

Expected result before the five assets exist: **11** lines from the first command, and the number `11` from the second.

| Expected Entry |
|:---|
| `./DATA_GLOSSARY.md` |
| `./README.md` |
| `./docs/AS_IS_TO_BE_GAP_ANALYSIS.md` |
| `./docs/FINDINGS_AND_RECOMMENDATIONS.md` |
| `./docs/LOCAL_ASSEMBLY_GUIDE.md` |
| `./docs/SALESFORCE_DASHBOARD_VIEW.md` |
| `./docs/SANDBOX_BUILD_RUNBOOK.md` |
| `./docs/SEMANTIC_TRANSLATION_MAP.md` |
| `./docs/VALIDATION_TEST_MATRIX.md` |
| `./payloads/lead_import_batch_01.csv` |
| `./payloads/web_form_payload_sample.json` |

The order printed by `sort` may differ from the table. The set must match.

### 4.2 Version Check

Each command counts the lines that contain a marker unique to the **current** version of a file. The marker was added in a late edit, so an older copy returns `0`.

`Git Bash`

```bash
grep -c "LOCAL_ASSEMBLY_GUIDE.md" README.md
grep -c "salesforce_pipeline_dashboard_overview.png" README.md
grep -c "Master-Detail" README.md
grep -c "lead_import_batch_01.csv" README.md
grep -c "N6" docs/SEMANTIC_TRANSLATION_MAP.md
grep -c "Pipe-delimited list" docs/SANDBOX_BUILD_RUNBOOK.md
grep -c "CR-01" docs/SANDBOX_BUILD_RUNBOOK.md
grep -c "47 cases" docs/VALIDATION_TEST_MATRIX.md
grep -c "Hosting Decision Record" docs/SALESFORCE_DASHBOARD_VIEW.md
grep -c "SAMPLE ARTIFACT" docs/FINDINGS_AND_RECOMMENDATIONS.md
grep -c "FINDINGS_AND_RECOMMENDATIONS.md" README.md
grep -c "GT-12" docs/AS_IS_TO_BE_GAP_ANALYSIS.md
grep -c "VR09_Country_Belongs_To_Territory" DATA_GLOSSARY.md
grep -c "record_count" payloads/web_form_payload_sample.json
grep -c "Intake_Country_Raw__c" DATA_GLOSSARY.md
grep -c "Intake_Country_Raw__c" docs/SEMANTIC_TRANSLATION_MAP.md
grep -c "Intake_Country_Raw__c" docs/VALIDATION_TEST_MATRIX.md
grep -c "Intake Country Raw" docs/SALESFORCE_DASHBOARD_VIEW.md
grep -c "Intake Country Raw" payloads/lead_import_batch_01.csv
wc -l payloads/lead_import_batch_01.csv
```

| Command Target | Expected Count | If Different |
|:---|:---|:---|
| `README.md`, `LOCAL_ASSEMBLY_GUIDE.md` | 1 | An older `README.md`. Download the latest card. |
| `README.md`, `salesforce_pipeline_dashboard_overview.png` | 4 | An older `README.md` |
| `README.md`, `Master-Detail` | 1 | An older `README.md` |
| `README.md`, `lead_import_batch_01.csv` | 1 | An older `README.md` |
| `docs/SEMANTIC_TRANSLATION_MAP.md`, `N6` | 2 | An older copy without the blank-value rule |
| `docs/SANDBOX_BUILD_RUNBOOK.md`, `Pipe-delimited list` | 1 | An older copy |
| `docs/SANDBOX_BUILD_RUNBOOK.md`, `CR-01` | 7 | An older copy, from before the `Country` dropdown change |
| `docs/VALIDATION_TEST_MATRIX.md`, `47 cases` | 1 | An older copy that says 46 |
| `docs/SALESFORCE_DASHBOARD_VIEW.md`, `Hosting Decision Record` | 1 | An older copy, or a wrong file |
| `docs/FINDINGS_AND_RECOMMENDATIONS.md`, `SAMPLE ARTIFACT` | 1 | A wrong file |
| `README.md`, `FINDINGS_AND_RECOMMENDATIONS.md` | 5 | An older `README.md` that does not link the findings document |
| `docs/AS_IS_TO_BE_GAP_ANALYSIS.md`, `GT-12` | 1 | A wrong file |
| `DATA_GLOSSARY.md`, `VR09_Country_Belongs_To_Territory` | 1 | A wrong file |
| `payloads/web_form_payload_sample.json`, `record_count` | 1 | A wrong file |
| `DATA_GLOSSARY.md`, `Intake_Country_Raw__c` | 4 | An older copy, from before the `Country` dropdown change |
| `docs/SEMANTIC_TRANSLATION_MAP.md`, `Intake_Country_Raw__c` | 4 | An older copy |
| `docs/VALIDATION_TEST_MATRIX.md`, `Intake_Country_Raw__c` | 6 | An older copy |
| `docs/SALESFORCE_DASHBOARD_VIEW.md`, `Intake Country Raw` | 3 | An older copy |
| `payloads/lead_import_batch_01.csv`, `Intake Country Raw` | 1 | An older `CSV` that would fail the import because `Country` holds aliases the dropdown rejects |
| `payloads/lead_import_batch_01.csv`, line count | `5` followed by the file name | A modified file. The `CSV` must have a header and 4 data rows. |

### 4.3 Link Check

`ls` fails with an error for any missing file, so this single command checks every file that `README.md` links to.

`Git Bash`

```bash
ls -l DATA_GLOSSARY.md docs/SEMANTIC_TRANSLATION_MAP.md docs/AS_IS_TO_BE_GAP_ANALYSIS.md docs/SANDBOX_BUILD_RUNBOOK.md docs/VALIDATION_TEST_MATRIX.md docs/SALESFORCE_DASHBOARD_VIEW.md docs/FINDINGS_AND_RECOMMENDATIONS.md
```

Expected output: seven lines, one per file, and no error.

---

## 5️⃣ Section 5 — Open in `VS Code` and Check Rendering

### 5.1 Open the Folder

`Git Bash`

```bash
code .
```

If `Git Bash` reports `code: command not found`, open `VS Code` from the `Start` menu, choose `File` > `Open Folder`, and select the `salesforce-pipeline-lead-routing` folder.

> 📌 **[DESIGN NOTE]**: `Git` is not integrated into this `VS Code` installation, so the `Source Control` panel may show a message that no `Git` repository or `Git` installation was found. Ignore it. Use `Git Bash` for every `Git` command.

### 5.2 Render Check

1. In the explorer panel, click `README.md`.
2. Press `Ctrl` + `Shift` + `V` to open the `Markdown` preview.
3. Scroll through the whole file.

| Check | Pass Condition |
|:---|:---|
| Tables | Every table shows borders, a header row, and aligned columns |
| Blockquotes | Every `[OPERATIONAL SYSTEM TRAP]` and other tagged block renders as an indented quote |
| Code capsules | Every field name, tool name, and file name appears in a gray monospace capsule |
| Text flowcharts | The vertical flow boxes line up with no broken borders |
| Images | Four broken-image icons. **This is expected until section 7.** |

Repeat the preview for every file in `docs/` and for `DATA_GLOSSARY.md`.

### 5.3 Data File Check

1. Click `payloads/web_form_payload_sample.json`.
2. Confirm `VS Code` shows no red error markers or underlines. A valid `JSON` file shows none.
3. Click `payloads/lead_import_batch_01.csv` and confirm it has 5 lines, each with 15 comma-separated values, with `PL-000002`'s currency shown as `£`.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Open `CSV` files only in `VS Code`. A spreadsheet application will convert values like `11-50` into dates, and saving from one will change the file. The file in the repository must stay exactly as delivered.

---

## 6️⃣ Section 6 — Initialize `Git` and Commit

### 6.1 Initialize

`Git Bash`

```bash
cd ~/Documents/portfolio-repos/salesforce-pipeline-lead-routing
git init
git branch -M main
git status
```

Expected output: `Initialized empty Git repository`, then a status listing the files as untracked, on branch `main`.

### 6.2 Set a Local Identity (Only if Section 1.2 Printed Nothing)

These commands apply to **this repository only**, because they omit the `--global` option. Supply your own name and your `GitHub` email address.

`Git Bash`

```bash
git config user.name "<your-name>"
git config user.email "<your-github-email>"
git config user.name
git config user.email
```

Expected output: the last two commands print the values you entered.

### 6.3 Stage Files Explicitly

The command names every file and folder. It deliberately avoids `git add .`, which would also stage any stray file in the folder.

`Git Bash`

```bash
git add README.md DATA_GLOSSARY.md docs payloads
git status
```

Expected output: 11 files listed under `Changes to be committed`, and no files listed under `Untracked files`.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: A message such as `warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it` is a normal line-ending notice on `Windows`. It does not indicate an error, and it does not need to be fixed.

### 6.4 Commit

`Git Bash`

```bash
git commit -m "Add salesforce-pipeline-lead-routing documentation set"
git log --oneline
git show --stat HEAD
```

Expected output: `git log --oneline` prints one line, and `git show --stat HEAD` lists the 11 committed files.

---

## 7️⃣ Section 7 — Add the Five Assets

Do this after you have the five images, following `docs/AS_IS_TO_BE_GAP_ANALYSIS.md`, `docs/SANDBOX_BUILD_RUNBOOK.md`, and `docs/SALESFORCE_DASHBOARD_VIEW.md`.

### 7.1 Required Names

| Image | Exact File Name | Produced By |
|:---|:---|:---|
| `As-Is` process canvas | `as_is_canvas.png` | `docs/AS_IS_TO_BE_GAP_ANALYSIS.md`, section 14 of the canvas specification |
| `To-Be` process canvas | `to_be_canvas.png` | `docs/AS_IS_TO_BE_GAP_ANALYSIS.md`, section 14 of the canvas specification |
| `Schema Builder` | `schema_builder_relationships.png` | `docs/SANDBOX_BUILD_RUNBOOK.md`, section 10.1 |
| `Salesforce` dashboard, full | `salesforce_pipeline_dashboard.png` | `docs/SALESFORCE_DASHBOARD_VIEW.md`, section 5.2 |
| `Salesforce` dashboard, header and four charts | `salesforce_pipeline_dashboard_overview.png` | `docs/SALESFORCE_DASHBOARD_VIEW.md`, section 5.2 |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **File names are case-sensitive on `GitHub` even though `Windows` ignores case.** An image named `As_Is_To_Be_Canvas.png` displays correctly in a local preview and appears broken on `GitHub`. Use the lowercase names exactly as shown.

### 7.2 Copy and Check

Replace the source path if your screenshots are saved elsewhere than `Downloads`.

`Git Bash`

```bash
cd ~/Documents/portfolio-repos/salesforce-pipeline-lead-routing
cp ~/Downloads/as_is_canvas.png assets/
cp ~/Downloads/to_be_canvas.png assets/
cp ~/Downloads/schema_builder_relationships.png assets/
cp ~/Downloads/salesforce_pipeline_dashboard.png assets/
cp ~/Downloads/salesforce_pipeline_dashboard_overview.png assets/
ls assets
grep -o "assets/[A-Za-z_.]*png" README.md | sort -u
```

Expected output: `ls assets` prints the five file names. The `grep` command prints the same five names, each preceded by `assets/`. The two lists must match character for character.

### 7.3 Redact Before Committing

Open each image in `VS Code` or an image viewer and check for personal information.

| Image | Likely Leak | Action |
|:---|:---|:---|
| `schema_builder_relationships.png` | The `Salesforce` username, your email, or the org domain in the browser address bar or header | Crop or blur |
| `as_is_canvas.png` and `to_be_canvas.png` | Nothing personal is expected, because the images are drawings with no account header | Open each once and confirm no personal name appears |
| `salesforce_pipeline_dashboard.png` and `salesforce_pipeline_dashboard_overview.png` | A browser tab, address bar, email address or org name | None expected, because the browser and `Salesforce` header are cropped out. Confirm that only the dashboard shows, with `Viewing as Dgs Analytics` as the only name. |

### 7.4 Commit the Assets

`Git Bash`

```bash
git add assets
git status
git commit -m "Add evidence screenshots"
git log --oneline
```

Expected output: 5 files under `Changes to be committed`, then a log with two lines.

---

## 8️⃣ Section 8 — Publish to `GitHub`

### 8.1 Create the Empty Repository in the Browser

1. Sign in to `github.com` and create a new repository.
2. Enter the values below.

| Setting | Entry |
|:---|:---|
| **Repository name** | `salesforce-pipeline-lead-routing` |
| **Visibility** | `Private` for now, switched to `Public` after section 9 |
| **Add a README file** | **Unticked** |
| **Add .gitignore** | **None** |
| **Choose a license** | **None** |

3. Create the repository.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Leave all three initialization options off. A repository created with a `README` or license already has a history that conflicts with the local one, and the first push will be rejected.

### 8.2 Set the Repository Description

In the repository's `About` panel, click the gear icon and paste the description below exactly. It is 231 characters, well inside the 350 limit.

```text
A zero-script Salesforce RevOps build: a data dictionary, validation rules, territory queues and a native dashboard that turn messy web-form sign-ups into classified, routed Lead records. Synthetic data, free Developer Edition org.
```

Optionally add these topics: `salesforce`, `revops`, `lead-routing`, `data-dictionary`, `data-governance`, `salesforce-dashboard`, `process-mapping`.

### 8.3 Connect and Push

Replace `<your-github-username>` with your own `GitHub` username.

`Git Bash`

```bash
cd ~/Documents/portfolio-repos/salesforce-pipeline-lead-routing
git remote add origin https://github.com/<your-github-username>/salesforce-pipeline-lead-routing.git
git remote -v
git push -u origin main
```

Expected output of `git remote -v`: two lines, `fetch` and `push`, each showing the address.

Expected output of `git push`: progress lines ending with `Branch 'main' set up to track 'origin/main'`.

| Situation | Meaning | Action |
|:---|:---|:---|
| A browser window opens asking you to sign in | `Git Credential Manager`, installed with `Git`, is requesting authorization | Sign in and authorize |
| `Authentication failed` after entering a password | `GitHub` no longer accepts account passwords for `Git` over `HTTPS` | Use the browser sign-in prompt, or a personal access token in place of the password |
| `remote origin already exists` | A remote was added before | Run `git remote -v` and compare the address. If it is wrong, run `git remote set-url origin` followed by the correct address. |
| `rejected` with a message about unrelated histories | The remote repository was created with a `README` or license | Delete the remote repository, recreate it with all initialization options off, and push again |

---

## 9️⃣ Section 9 — Pre-Publication Audit

Run the audit while the repository is still `Private`.

### 9.1 Automated Checks

`Git Bash`

```bash
cd ~/Documents/portfolio-repos/salesforce-pipeline-lead-routing
grep -rn "@" --include="*.md" --include="*.json" --include="*.csv" . | grep -v "example.com" | cut -c1-140
grep -rn -i -E "password|api key|secret|token=" --include="*.md" --include="*.json" --include="*.csv" . | cut -c1-140
git status
git ls-files | wc -l
```

| Command | Expected Output |
|:---|:---|
| First `grep` | **One** line, from `docs/VALIDATION_TEST_MATRIX.md`, which mentions the `@` character in a spreadsheet warning. Any other line is an email address that is not `example.com` and must be removed. |
| Second `grep` | The lines in the files that discuss passwords or tokens in a procedural sense, such as the `GitHub` sign-in note. It must contain **no actual credential**. |
| `git status` | `nothing to commit, working tree clean` |
| `git ls-files` count | `17` once all assets and the `LICENSE` are committed. `11` before. |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The second `grep` may print lines even though the repository is clean, because several documents use the words `password` and `token` in explanations. Read each line. The audit passes if none contains a real secret.

### 9.2 Manual Checks

| # | Check | Pass Condition |
|:--|:---|:---|
| 1 | Synthetic data only | Every email ends in `example.com`, and every name and company is invented |
| 2 | No personal details | No home address, phone number, employer name, or personal email appears in any file or image |
| 3 | Images display | On the `GitHub` page for `README.md`, all four embedded images render, the link under the dashboard image opens the full dashboard image, and no broken-image icon appears |
| 4 | Links work | Every link in `README.md` opens the right file on `GitHub` |
| 5 | Tables render | Tables in each file show borders and aligned columns on `GitHub` |
| 6 | `JSON` renders | `payloads/web_form_payload_sample.json` displays with `GitHub`'s formatting and no error |
| 7 | Description | The `About` panel shows the description from section 8.2 |
| 8 | Honest claims | `README.md` describes the 10-hour figure as a scenario premise, and no file claims a real result |
| 9 | Status of claims | Any test result you quote publicly was actually observed in the Execution Log of `docs/VALIDATION_TEST_MATRIX.md` |

### 9.3 Switch to Public

When every check passes:

1. Open the repository on `github.com`.
2. Open `Settings`, scroll to the danger zone, and choose the option to change visibility.
3. Select `Public` and confirm.

---

## 🔧 Troubleshooting

| Symptom | Likely Cause | Fix |
|:---|:---|:---|
| `git: command not found` | `Git` is not installed, or you are not in `Git Bash` | Open `Git Bash` from the `Start` menu |
| `fatal: not a git repository` after section 6.1 | You are in the wrong folder | Run `pwd` and `cd` to the repository folder |
| `Please tell me who you are` on commit | No identity is configured | Complete section 6.2 |
| `README.md` shows broken images in the preview | The assets are not yet copied | Expected until section 7 |
| `GitHub` shows broken images but the local preview works | A file name differs in case from the `README.md` link | Rename the file to the exact lowercase name in section 7.1, then commit |
| `git add` reports `pathspec ... did not match any files` | A file or folder name is misspelled, or a file is missing | Run `ls` and compare to section 4.1 |
| A file shows modified immediately after copying | Line-ending conversion | Normal on `Windows`. No action needed. |
| `Permission denied` or a request to sign in during push | Authorization is not complete | Complete the browser sign-in, or use a token |
| The first-push error mentions `unrelated histories` | The `GitHub` repository was initialized with files | See the table in section 8.3 |

---

## 🚧 Known Limits

| # | Limit | Consequence |
|:--|:---|:---|
| 1 | Commands were not executed on your machine | They use standard `Git` and `bash` syntax, but a difference in your setup would only show on screen |
| 2 | The `Downloads` location is assumed | A redirected or cloud-synced folder needs a different path |
| 3 | `code .` depends on `VS Code` being on the command path | The manual fallback is given |
| 4 | The audit searches for obvious personal strings in text files only | It cannot inspect the contents of images. Section 7.3 covers images manually. |
| 5 | The version check relies on marker text | A hand-edited file could pass or fail it for the wrong reason |
| 6 | Content of the five assets is not checked by this guide | Their correctness is checked in the documents that produce them |

---

## 🔁 Completion Criteria

The repository is complete when all of the following are true.

| # | Criterion |
|:--|:---|
| 1 | `git ls-files` prints 17 and `git status` reports a clean working tree |
| 2 | The four embedded images render on the `GitHub` `README.md`, and the dashboard link opens the full image |
| 3 | The first audit command in section 9.1 returns only the one expected line |
| 4 | The Execution Log in `docs/VALIDATION_TEST_MATRIX.md` has been completed, or the repository states nowhere that the tests passed |
| 5 | The repository is set to `Public` |
