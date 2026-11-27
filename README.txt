NDVI Crop Calendar Dashboard

A web viewer for NDVI charts and crop calendars (planting / harvest dates) for Thailand, Cambodia, Laos and India.

Repo structure
Location	Contents	Notes
branch main	Code only (index.html, .gitignore, scripts)	No JSON data
branch gh-pages	The website + all JSON data	Recreated on every deploy (history does not accumulate)

Data lives in the folders thailand/, cambodia/, laos/, india/. They are listed in .gitignore, so they never enter main.

Each country has these files:

raw_index.json – index telling which province file each ID is in
raw/<province>.json – NDVI data split by province
est_ndvi.json – estimated planting / harvest dates for each plot
Weekly data update
Run readcsv_json_test_v3_GIT.py. It writes the JSON files to D:\GIT_HUB\ndvi_dashboard (old raw/*.json files are deleted before the new ones are written).
Run python deploy_gh_pages.py and type yes when asked.
Wait about 1–2 minutes, then open the site. Press Ctrl+F5 if you still see old data.

No need to commit the data in GitHub Desktop.

Editing the web page (index.html)
Edit the file and test it locally.
Commit and push to main as usual.
Run python deploy_gh_pages.py to publish it.
First-time setup (already done)
Settings → Pages → Deploy from a branch → gh-pages / (root)
.gitignore contains thailand/, cambodia/, laos/, india/, __pycache__/
deploy_gh_pages.py has SOURCE, REPO and HTML set at the very top of the file
Adding a new country

Three places need to be edited (example: adding a vietnam/ folder).

.gitignore – add the line vietnam/ before running the data script for the first time. Otherwise the data will enter main and the repo will grow.
deploy_gh_pages.py – add "vietnam" to the COUNTRIES list at the top of the file. If you don't, the new country will not be sent to the website.
index.html – the country must be added to the web page (country list and data path). Check the code to see exactly which places need editing before adding it.

Make sure the new folder has raw_index.json, raw/ and est_ndvi.json, then run python deploy_gh_pages.py.

Alternative: if you don't want to edit .gitignore every time, switch to an "ignore everything except the listed code files" style (/* followed by !index.html, !README.md, etc.). The catch is that whenever you add a new code file you must add its !filename line yourself.

Cautions
deploy_gh_pages.py uses git push --force on the gh-pages branch only. Old data on gh-pages is replaced completely. The source data is the CSV files on OneDrive and can be regenerated with the scripts.
Never remove the country folders from .gitignore, otherwise the data will enter main and the repo will grow every week.
The deploy script needs Git installed on the machine and you must already be logged in to GitHub.
Before deploying, check that all 4 countries have raw_index.json; otherwise the script stops with an error message.
Cambodia data: est_ndvi.json contains more plots than have NDVI data in raw (checked 2026-11-19). Plots without raw data will have no NDVI line.
Troubleshooting
Symptom	Common cause	Fix
Site opens but shows no data	Not deployed yet, or Pages points to the wrong branch	Check that the gh-pages branch has the country folders and that Pages is set correctly
Old data is shown	Browser cache	Press Ctrl+F5
Missing ... raw_index.json	The data script has not been run yet	Run readcsv_json_test_v3_GIT.py first
git push failed	Not logged in to GitHub, or no permission	Try a normal git push once to log in
python not recognized	PATH is not set	Use py deploy_gh_pages.py
A province disappeared after the update	No plots in that province this round	Normal – that province's file is deleted and left out of the index

Git repo size API
https://api.github.com/repos/gisfitt/ndvi_dashboard