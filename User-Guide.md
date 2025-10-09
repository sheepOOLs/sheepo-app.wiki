# User Guide

### Step 1:
[Register app in Office 365](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app)

### Step 2:
Setup redirect URL
* https://replace-with-your-extension-id.chromiumapp.org/page.html
* chrome-extension://replace-with-your-extension-id/page.html

Get tenant and client id.

[how to find chrome extension id?](https://www.google.com/search?q=how+to+find+chrome+extension+id%3F)

### Step 3:
Download and extract the extension zip file for testing beta version.

[Download](https://github.com/sheepOOLs/sheepo-app/blob/main/sheepO-v09-beta.zip)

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

### Troubleshoot Tips:
* Use developer tool (F12, Inspect) and check the console logs.
* Log the error as an [Issue](https://github.com/sheepOOLs/sheepo-app/issues).
