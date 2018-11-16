The purpose of this page to help you resolve the issues caused by VS not being able to download the latest version of Azure Functions Core Tools. You can resolve it in one of the two ways.

### Manually forcing Visual Studio to download the latest version of CLI on start up.

Steps:
1. Make sure the Azure Functions and Web Jobs Tools version is 15.10.2046.
2. Close all instances of VS
3. Open %localappdata%\AzureFunctionsTools
4. Rename %localappdata%\AzureFunctionsTools to AzureFunctionsTools_bak
5. Rename %localappdata%\.templateengine to templateengine_bak
6. Go to File -> New -> Project -> Azure Functions -> Click OK
7. You should see the New Project dialog box 
![image](https://user-images.githubusercontent.com/8119379/48642625-4c55f980-e992-11e8-8cd6-c2ddcb549b10.png)
8.	Wait for the update to complete

### Run this script to fetch the latest CLI for you.
