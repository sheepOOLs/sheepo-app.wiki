# Security and Data Protection 🛡️

Our extension is designed with **security** and **ease of use** as top priorities, allowing you to manage your Azure resources without compromising your data.

---

## Key Security Advantages

We've eliminated common security hurdles and simplified access:

* **No Command-Line Interface (CLI) Required:** The extension removes the need to download the **Azure CLI** or write complex **script code**. This significantly reduces the chances of errors or unauthorized command execution inherent in manual scripting, offering a safer way to interact with your environment.
* **Leverages Existing Azure Security:** Access is controlled entirely through **Microsoft Entra ID** (formerly Azure Active Directory). This means the extension respects your organization's existing, robust access policies and multi-factor authentication requirements.
* **Permissions Stay Untouched:** You can grant team members access to the data displayed by the extension *without* having to modify their underlying **user permissions** or roles in Azure. This follows the principle of **least privilege**, enhancing security by limiting broad access rights.

---

## Technical Safeguards

The extension uses modern, secure development practices to protect your data:

* **Secure API Data Fetching:** All data retrieval is performed using the **Microsoft Graph API**. This is the standard, secure, and officially supported method for interacting with Azure services.
* **No External Dependencies:** The extension operates entirely within your browser and Azure environment. We use **no external 3rd party services**, eliminating the risk of data exposure to outside parties.
* **Local Data Caching:** Any data that is temporarily stored to improve performance is **cached locally** within your browser's secure storage. No data is stored on our servers or transmitted to any external service. 

