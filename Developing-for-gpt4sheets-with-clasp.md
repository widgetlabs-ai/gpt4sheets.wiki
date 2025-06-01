# Quickstart tips for using clasp
1. Install clasp: `npm install -g @google/clasp`

2. Clone the main branch to local. Note that "clasp.json" is in .gitignore, so this file is not synced to remote. .clasp.json.example shows what this file looks like

3. In the terminal, type `clasp login` and log in with the google account which you will use for googlesheets development

4. Create a new Google Sheet manually in your Google Drive. Copy the Sheet ID from the URL:
`https://docs.google.com/spreadsheets/d/THIS_IS_THE_SHEET_ID/edit`

5. Use the following command:

`clasp create --title "My Sheet-bound Script" --type sheets --parentId <SHEET_ID>`

--title: Name of the Apps Script project.

--type sheets: Tells clasp this is a container-bound script for Sheets.

--parentId: The ID of the existing Google Sheet to bind the script to.

Replace <SHEET_ID> with the actual Sheet ID from your URL.

6. You can then push the code in local to this project using `clasp push` and test your changes in the sheet. 