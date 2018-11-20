The purpose of this page to help you resolve the issues caused by VS not being able to download the latest version of Azure Functions Core Tools. You can resolve it in one of the three ways.

1. [Force Visual Studio to download on start up.](https://github.com/Azure/azure-functions-tooling-feed/wiki/Fixing-Azure-Function-Core-Tools-download-issues-for-Visual-Studio#force-visual-studio-to-download-on-start-up)
2. [Execute an Automated script.](https://github.com/Azure/azure-functions-tooling-feed/wiki/Fixing-Azure-Function-Core-Tools-download-issues-for-Visual-Studio#execute-an-automated-script)
3. [Manually download and extract all the artifacts.](https://github.com/Azure/azure-functions-tooling-feed/wiki/Fixing-Azure-Function-Core-Tools-download-issues-for-Visual-Studio#manually-download-and-extract-all-the-artifacts)

## Force Visual Studio to download on start up.
Steps:
1. Make sure the latest version of Azure Functions and Web Jobs Tools version is installed.
    1. Open Visual Studio, `Go to Tools -> Extension and Updates -> Updates`
    2. Select "Azure Functions and Web Jobs Tools", Click update
    <img src="https://user-images.githubusercontent.com/8119379/48643038-7f4cbd00-e993-11e8-868b-63146fb80061.png" width="600">
2. Close all instances of VS
3. Open `%localappdata%\AzureFunctionsTools`
4. Rename `%localappdata%\AzureFunctionsTools` to AzureFunctionsTools_bak
5. Rename `%localappdata%\.templateengine` to templateengine_bak
6. Go to `File -> New -> Project -> Azure Functions -> Click OK`
    - You should see the New Project dialog box.   
    <img src="https://user-images.githubusercontent.com/8119379/48642625-4c55f980-e992-11e8-8cd6-c2ddcb549b10.png" width="500">
8. Wait for the update to complete

## Execute an Automated script
1. Make sure the latest version of Azure Functions and Web Jobs Tools version is installed.
    1. Open Visual Studio, `Go to Tools -> Extension and Updates -> Updates`
    2. Select "Azure Functions and Web Jobs Tools", Click update
    <img src="https://user-images.githubusercontent.com/8119379/48643038-7f4cbd00-e993-11e8-868b-63146fb80061.png" width="600">
2. Close all instances of VS
3. Download and execute this Powershell script: [GetCoreToolsForVS](https://github.com/Azure/azure-functions-tooling-feed/releases/download/2.11.1/GetCoreToolsForVS.ps1).
4. Open Visual Studio, Go to `File -> New -> Project -> Azure Functions -> Click OK`
    - You should see the New Project dialog box.   
    <img src="https://user-images.githubusercontent.com/8119379/48642625-4c55f980-e992-11e8-8cd6-c2ddcb549b10.png" width="500">
5. Wait for the update to complete. (This should finish very quickly now).

## Manually download and extract all the artifacts.
1. Make sure the latest version of Azure Functions and Web Jobs Tools version is installed.
    1. Open Visual Studio, `Go to Tools -> Extension and Updates -> Updates`
    2. Select "Azure Functions and Web Jobs Tools", Click update
    <img src="https://user-images.githubusercontent.com/8119379/48643038-7f4cbd00-e993-11e8-868b-63146fb80061.png" width="600">
2. Close all instances of VS.
3. Open [Core tools feed](https://functionscdn.azureedge.net/public/cli-feed-v3.json).
4. Make note of v1 and v2 release versions.
5. Download the cli.zip, itemTemplates and projectTemplates for the corresponding release.
6. Create the following file structure
    - `%localappdata%\AzureFunctionsTools\Releases\{releaseVersion}\cli\{extracted cli zip contents}`
    - `%localappdata%\AzureFunctionsTools\Releases\{releaseVersion}\templates\ItemTemplates.nupkg`
    - `%localappdata%\AzureFunctionsTools\Releases\{releaseVersion}\templates\ProjectTemplates.nupkg`
6. Rename `%localappdata%\.templateengine` to templateengine_bak or Delete `%localappdata%\.templateengine` contents
7. Go to `File -> New -> Project -> Azure Functions -> Click OK`
    - You should see the New Project dialog box.   
    <img src="https://user-images.githubusercontent.com/8119379/48642625-4c55f980-e992-11e8-8cd6-c2ddcb549b10.png" width="500">
8. Wait for the update to complete. (This should finish very quickly now).