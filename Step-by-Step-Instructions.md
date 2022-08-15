# Clone this repo
> we are clone this repo to a new folder named `GSA` and entering into it
```
git clone https://github.com/Telestosatt/Generate-Service-Accounts GSA && cd GSA
```
# Getting the credentials.json file
* Visit the [Google Cloud Platform](https://console.developers.google.com/apis/credentials)
* Go to the OAuth consent screen tab, fill the form and save it
* Then go to the Credentials tab and click on Create Credentials -> OAuth client ID
* Choose Desktop from the list and click on the Create button
* Now click on the Download JSON button to download the credential file
* Rename it to `credentials.json` and put it in `GSA` folder.
* Then run the below script

```
pip3 install google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

# Getting the Service Account files

**Warning: It is not recommended to make a lot of projects, just one project and 100 SAs will allow a plenty of use. It's also possible that over abuse might get the projects banned by Google.**

NOTE: If you have created SAs in the past from this script, you can also just re-download the keys/json files by running the below script

```
python3 gen_sa.py --download-keys PROJECTID
```
There are two methods available for creating Service Accounts

* Creating SAs in existing project
* Creating SAs in new project

### Creating SAs in existing project (Recommended)
* List projects ids
```
python3 gen_sa.py --list-projects
```
* Enable services
```
python3 gen_sa.py --enable-services PROJECTID
```
* Create Sevice Accounts
```
python3 gen_sa.py --create-sas PROJECTID
```
* Download Sevice Accounts
```
python3 gen_sa.py --download-keys PROJECTID
```
> Note: Remember to replace PROJECTID with your project id

### Creating SAs in new project
* Run the below script to generate Service Accounts and download automatically
```
python3 gen_sa_accounts.py --quick-setup 1 --new-only
```
# How to add SAs into Shared Drive
2 ways possible
* Extract SA emails from json files, make a group of all such emails and add group in shared drive(s) (recommended) 
* Directly add to shared drive 
(not recommended because you need to do this every time you want to add SAs to a shared drive, if SAs are not already added ofc)

## Google group method
* Go into the accounts folder
```
cd accounts
```
> we are going to Grab email addresses form all SA json files and put them into a emails.txt file

* For Windows using PowerShell
```
$emails = Get-ChildItem .\**.json |Get-Content -Raw |ConvertFrom-Json |Select -ExpandProperty client_email >>emails.txt
```
* For Linux / MacOs
```
grep -oPh '"client_email": "\K[^"]+' *.json > emails.txt
```
* Come out of the accounts folder
```
cd ..
```
**Now add emails from emails.txt to a Google Group, then add that Google Group to your Shared Drive with necessary permissions.**

**After that delete email.txt file from the accounts folder.**

## Directly add to shared drive
```
python3 add_to_team_drive.py -d SharedTeamDriveID
```
> SharedTeamDriveID is the ID of shared drive

***
# Getting this error 

'python3' is not recognized as an internal or external command, operable program or batch file.
Use `python` or `py` instead of `python3`