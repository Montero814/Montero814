# Upload and Update Instructions

This ZIP has two folders:

| Folder | Upload to GitHub? |
| --- | --- |
| `FitZone-IT-Support-Portfolio/` | **Yes**: the repository content |
| `_PRIVATE-Review-Package-DO-NOT-UPLOAD/` | **No**: reports, profile template and these instructions |

Nothing was published and your GitHub account was not accessed. This version replaces the earlier package: the figure numbers changed (A1-A13, O1-O12, E1-E4), so replace the whole repository content rather than adding files on top.

## Before you upload (checklist)

- [ ] Read `Missing-Evidence-and-Discrepancies-Report.md`, section 1 (privacy) first.
- [ ] If the earlier MariaDB screenshot with a visible password was ever shared or uploaded, change the `osticketuser` password and update osTicket's config.
- [ ] Decide on N1 (resource group name) and N4 (the "Cannot log in" ticket screenshots).
- [ ] Fix the PDF layout issues in section 3 of the report in your Word file, export with Save As > PDF, and replace `FitZone-IT-Support-Project.pdf`.
- [ ] Open `README.md` and delete CourseCareers rows that are not part of your course.
- [ ] Do not upload your original Word file or the raw screenshot ZIPs.

## First upload (browser)

1. Unzip `FitZone-IT-Support-Portfolio.zip`.
2. Open https://github.com/Montero814/FitZone-IT-Support-Portfolio and sign in.
3. Click **Add file > Upload files**.
4. Select **everything inside** the unzipped `FitZone-IT-Support-Portfolio` folder (README.md, the PDF and the 11 numbered folders) and drag it in. Drag the contents, not the outer folder.
5. The repository has about 80 files, under the browser limit of 100 per upload. If the browser refuses folders, upload in two batches: folders 01-06, then 07-11 plus README.md and the PDF.
6. Commit message: `Add FitZone Azure IT Support portfolio`, then **Commit directly to the main branch**.

## Updating a repository that already has the older version

The screenshot file names changed, so the old image files will otherwise stay behind.

1. On GitHub, open each old `screenshots` folder, click the **...** menu, and delete old files (or delete the old numbered folders and re-upload all 11).
2. Upload the new contents as above and commit with `Update portfolio with revised project document`.
3. Or use Git:

```bash
git clone https://github.com/Montero814/FitZone-IT-Support-Portfolio.git
cd FitZone-IT-Support-Portfolio
git rm -r .          # removes the old files
# copy the CONTENTS of the unzipped FitZone-IT-Support-Portfolio folder here
git add .
git commit -m "Update portfolio with revised project document"
git push
```

## After uploading

- [ ] The README shows the diagram and thumbnails.
- [ ] Click each lab link and a few images.
- [ ] Click the gear next to **About** and add: *Azure lab: Windows Server 2022, Active Directory, DNS, SMB file share and osTicket help desk.* Topics: `azure`, `active-directory`, `windows-server`, `osticket`, `help-desk`, `it-support`, `powershell`.
- [ ] Pin the repository to your profile.

## Optional: profile README

`GitHub-Profile-README-Template.md` is only a template. Your existing profile README (`Montero814/Montero814`) was not touched.

## Checks run before delivery

- All 25 new screenshots extracted from the PDF and 4 earlier ones kept; all renamed descriptively.
- Every README image and link path checked by script.
- No passwords, tokens or public IP addresses in the repository files or images.
