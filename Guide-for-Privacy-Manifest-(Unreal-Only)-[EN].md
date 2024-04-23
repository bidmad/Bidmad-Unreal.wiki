# Guide for Privacy Manifest (Unreal Only) [EN]

Beginning of May 1, Apple will be enforcing developers to integrate Privacy Manifest into their applications to allow better understanding of privacy specifics by the App Store users. [Privacy updates for App Store submissions](https://developer.apple.com/news/?id=3d8a9yyh)

And in doing so, if you do not embed a correct privacy manifest file into your app, AppStore will reject your application with an email, detailing what APIs used in your app require the description of reasons for usage.

Because the privacy manifest file does not apply to static frameworks, the following instruction on how to apply the manifest file manually is provided. 

And, in terms of our BidmadSDK & dependent Ad Network SDKs, the following privacy manifest guide will cover the data usage & API usage. However, your application may require additional description. So, please refer to the Apple's guide to further check if your application requires any additional descriptions: [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api)

#### Embedding the privacy manifest file to your app

1. Download the privacy manifest file template. The file covers the API usage of BidmadSDK & dependent ad networks only. Depending on your API usage or SDK · Plugin usage, your application may require additional statements. In such cases, please modify the downloaded file accordingly.

    [Privacy Manifest File Link](https://drive.google.com/file/d/1ptpg6ant4BISVG39dBNFRaFY-EEnV1jH/view?usp=sharing)

2. Locate the IOS.Automation.sln project file in Unreal Engine Source folder. The source folder can typically be located at the following path: /Users/Shared/Epic Games/UE_4.27/Engine/Source/Programs/AutomationTool/IOS/IOS.Automation.sln

    ![Locate IOS Automation Project](https://i.imgur.com/JtwCuU7.png)

3. Using VS Code or Visual Studio, open the IOS.Automation.sln project, and open IOSPlatform.Automation.cs file.

    ![Open IOS Platform automation code](https://i.imgur.com/uaNyyMi.png)

4. Inside the IOSPlatform.Automation.cs file, locate "GetFilesToDeployOrStage(~)" method. And, inside the method, you will be able to find "// copy the icons from the game (may stomp the engine copies)" comment.

    ![Code block location](https://i.imgur.com/QzF5Y8P.png)

5. Inside the located code block, place the following code.

    ```
    // Privacy manifest
    DirectoryReference PrivacyDataPath = DirectoryReference.Combine(SC.ProjectRoot, "Build", PlatformName);
    FileReference PrivacyManifestFile = FileReference.Combine(PrivacyDataPath, "PrivacyInfo.xcprivacy");
    if (File.Exists(PrivacyManifestFile.FullName.Replace("\\", "/")))
    {
        SC.StageFile(StagedFileType.SystemNonUFS, PrivacyManifestFile, new StagedFileReference("PrivacyInfo.xcprivacy"));
    }
    ```

6. The resulting code may look like the following image. Please build the IOS Automation project to finalize changes in code.  

    ![Final code look](https://i.imgur.com/3Zn5Uom.png)

7. Go back to your Unreal Engine game project folder. Go to Build → IOS folder. If such folders don't exist, create the folders. And, place the downloaded privacy manifest file(PrivacyInfo.xcprivacy) into the Build/IOS folder. The resulting folder structure may look like the following image.

    ![Privacy Manifest file location](https://i.imgur.com/RktRwfD.png)

**Done! When building your application, your app now contains Privacy Manifest file.**
