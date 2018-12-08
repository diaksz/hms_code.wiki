Welcome to the hms_code wiki!
**Google Sheets**
=============================
Set up (see: https://developers.google.com/sheets/api/quickstart/python for help)

1. Make a new directory for this stuff
2. pip install --upgrade google-api-python-client oauth2client
3. Go to the link, click "enable google sheets api" --> create new project --> download configuration file. Add this file to the new directory and name it "credentials.json"
4. Create a file named quickstart.py and copy the code from the link in step 3. *Change line 7 to: SCOPES ='https://www.googleapis.com/auth/spreadsheets'* 
5. Run quickstart.py . This should open a new window, just follow the steps and make sure that the authentication passes.
6. Check your directory. There should be a new file named token.json. Open it and make sure that the "scopes" reads as https://www.googleapis.com/auth/spreadsheets