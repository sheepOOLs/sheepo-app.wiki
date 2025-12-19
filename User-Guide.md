# User Guide

### Step 1:
[Register app in Office 365](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app)

### Step 2:
Setup redirect URL, go to Manage -> Manifest, under 'web' add URL to redirectUris array.
* https://replace-with-your-extension-id.chromiumapp.org/page.html
* chrome-extension://replace-with-your-extension-id/page.html

Check "Access Token" and "ID Token" under Manage -> Authentication -> Settings.

Save.

Get tenant and client id.

[how to find chrome extension id?](https://www.google.com/search?q=how+to+find+chrome+extension+id%3F)

### Step 3:
Download and extract the extension zip file for testing beta version.

[Download](https://github.com/sheepOOLs/sheepo-app/blob/main/SheepO-v09-beta.zip)


### Step 4:
In Chrome browser, open Manage Extension
* Enable Developer mode.
* Load unpacked - select extension folder from step 3.
* Enable extension.

[How to enable developer mode?](https://www.google.com/search?q=how+to+enable+developer+extension+mode+chrome)

### Step 5:
* Select extension to run.
* Enter tenant id and client id from step 2.
* Login
* Refresh User or Group

### Step 6:
* Add an issue or start a discussion for further help.

### Troubleshooting Tips:
* Use developer tool (F12, Inspect) and check the console logs.
* Log the error as an [Issue](https://github.com/sheepOOLs/sheepo-app/issues).

### Screenshots:

Extension start page:

<img width="1060" height="860" alt="sheepO-screenshot1" src="https://github.com/user-attachments/assets/90f664ad-09ef-4a95-8b8f-72b823c6247a" />


Setting panel:

<img width="1071" height="870" alt="sheepO-settings" src="https://github.com/user-attachments/assets/1db911d6-4cce-469e-9fef-82dbfa628986" />


Login and load users by clicking refresh button:

<img width="1235" height="935" alt="sheepO-users" src="https://github.com/user-attachments/assets/5eab9bcd-d025-4a72-8d54-114f0749def8" />

Change user properties:

<img width="1232" height="932" alt="sheepO-columns" src="https://github.com/user-attachments/assets/5140a506-c05e-436a-8db3-dc28067be7a2" />
