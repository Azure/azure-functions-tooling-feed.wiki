The purpose of this page to help you resolve the issues caused by VS not being able to download the latest version of Azure Functions Core Tools. You can resolve it in one of the two ways.

1. [Force Visual Studio to download on start up.](https://github.com/Azure/azure-functions-tooling-feed/wiki/Fixing-CLI-download-issues-for-Visual-Studio#force-visual-studio-to-download-on-start-up)
2. [Use an Automated script.]()

### Force Visual Studio to download on start up.
Steps:
1. Make sure the latest version of Azure Functions and Web Jobs Tools version is installed.
    1. Open Visual Studio, Go to Tools -> Extension and Updates -> Updates
    2. Select "Azure Functions and Web Jobs Tools", Click update
    ![image](https://user-images.githubusercontent.com/8119379/48643038-7f4cbd00-e993-11e8-868b-63146fb80061.png)
2. Close all instances of VS
3. Open %localappdata%\AzureFunctionsTools
4. Rename %localappdata%\AzureFunctionsTools to AzureFunctionsTools_bak
5. Rename %localappdata%\.templateengine to templateengine_bak
6. Go to File -> New -> Project -> Azure Functions -> Click OK
7. You should see the New Project dialog box 
![image](https://user-images.githubusercontent.com/8119379/48642625-4c55f980-e992-11e8-8cd6-c2ddcb549b10.png)
8.	Wait for the update to complete

### Use an Automated script
