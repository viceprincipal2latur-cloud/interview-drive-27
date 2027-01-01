# Podar Interview Drive 2027: setup guide

## Files
| File | Used for | Where it goes |
|---|---|---|
| podar-registration-enhanced.html | Candidate registration (QR code) | GitHub |
| podar-exam-portal-auto-fetch.html | Written exam | GitHub |
| Questions.gs | Exam questions and answers | Google Apps Script only, never GitHub |
| podar-demo-portal-no-exam-scores.html | Demo evaluation | GitHub |
| podar-panel-portal.html | Interview panel | GitHub |
| logo.jpeg | School logo | GitHub |
| Code.gs | Saves and fetches data | Google Apps Script only |

## Step 1: Google Sheet and script
1. Open last year's recruitment Sheet. Keep the candidate sheet as the **first tab**.
2. Go to **Extensions > Apps Script**. Copy your old code somewhere safe.
3. If you want `generateStatistics`, move it to a new script file named `Stats`.
4. Replace the old code with `Code.gs`. Add a script file named `Questions`, paste in `Questions.gs` and save.
5. In **Project Settings > Script Properties**, add `PANEL_PIN` with a PIN of your choice. After step 6, `DEMO_CODES` appears there with one new code per subject.
6. In the editor, select `setup`, click **Run** and allow the permissions.
7. Go to **Deploy > Manage deployments > Edit > New version > Deploy**. Execute as **Me**, access **Anyone**.

The pages already contain last year's script link. Editing the existing deployment keeps that link.
If you create a **new** deployment or Sheet, replace the `script.google.com/.../exec` link in all four HTML pages.

## Step 2: Website on GitHub Pages
1. Sign in at github.com and open last year's repository (or create a new **public** one).
2. Click **Add file > Upload files**, drag in all the GitHub files listed above, and click **Commit changes**.
3. Go to **Settings > Pages**. Under Source choose **Deploy from a branch**, then **main** and **/ (root)**, and save.
4. Wait a few minutes. Your pages will be at `https://USERNAME.github.io/REPOSITORY/FILENAME.html`.

## Step 3: QR code
Open the registration page in Chrome, choose **Share > Create QR code**, download and print it.
Last year's QR code works only if the page address is exactly the same. Scan it to check.

## Step 4: Test before the drive
1. Scan the QR code on a phone, add a photo and register.
2. Check the new row in the Sheet and the photo in the Drive folder **Interview Drive 2027 Photos**.
3. Take the exam with that token.
4. Submit a demo evaluation.
5. Open the panel page, enter the PIN, your name and the token.
6. Check photo, details and marks. Choose a colour, submit and save the PDF.

## On the day
Registration (scan QR, get token) > Exam > Demo > Interview panel.
Non-teaching candidates go straight to the interview.

## If something goes wrong
| Problem | Check |
|---|---|
| Registration not confirmed | Internet, script access set to **Anyone**. Check the Sheet before registering again. |
| Wrong panel PIN | `PANEL_PIN` in Script Properties |
| Token not found | Token spelling, and that the candidate sheet is the first tab |
| Changes to the script have no effect | Deploy a **New version** |
| Page shows old design | Wait a few minutes, then refresh |

Keep the PIN with panellists only. Do not upload candidate data or photos to GitHub.
