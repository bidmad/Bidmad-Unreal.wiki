## Shortcuts to language-specific guides

- [Unreal Build Tool Modification Guide for iOS Build [KR]](#unreal-build-tool-modification-guide-for-ios-build-kr)<br>
- [Unreal Build Tool Modification Guide for iOS Build [EN]](#unreal-build-tool-modification-guide-for-ios-build-en)<br>

# Unreal Build Tool Modification Guide for iOS Build [KR]

iOS에서 Bidmad 플러그인을 올바르게 설치하려면 아래 가이드를 따르십시오.

1. /Users/Shared/Epic Games/UE_<YOUR_UNREAL_VERSION>/Engine/Source/Programs/UnrealBuildTool 폴더로 이동합니다.
2. Visual Studio를 사용하여 UnrealBuildTool.csproj 파일을 엽니다.
3. 프로젝트 구조 내 UnrealBuildTool → ProjectFiles → Xcode에서 XcodeProject.cs 파일을 찾습니다.
4. XcodeProject.cs 파일을 수정합니다.
     1. XcodeProject.cs 파일에서 AppendLegacyTargetBuildConfiguration 메서드를 검색합니다.
     2. AppendLegacyTargetBuildConfiguration 메서드에서 아래 이미지와 같이 VALID_ARCHS 및 SUPPORTED_PLATFORMS 빌드 설정을 추가하는 코드를 찾아보세요. VALID_ARCHS 및 SUPPORTED_PLATFORMS가 여러 개 발견되면 Mac이 아닌 iOS용 코드 섹션을 찾아 수정하십시오.
     ![valid-archs-supported-platforms-section](https://i.imgur.com/cyrTVGQ.jpg)
     3. 이제 아래 이미지와 같이 VALID_ARCHS와 SUPPORTED_PLATFORMS 설정 코드 사이에 `Content.Append("\t\t\t\tALWAYS_EMBED_SWIFT_STANDARD_LIBRARIES = YES;" + ProjectFileGenerator.NewLine);`을 추가합니다.
     ![always-embed-swift-added](https://i.imgur.com/IkCQedq.jpg)
5. 프로젝트 구조 내 UnrealBuildTool → Platform → IOS에서 IOSToolChain.cs 파일을 찾습니다.
6. IOSToolChain.cs 파일을 수정합니다.
     1. IOSToolChain.cs 파일에서 GetLinkArguments_Global 메서드를 검색합니다.
     2. GetLinkArguments_Global 메소드에서 아래 이미지와 같이 Result 변수에 " -rpath @executable_path/Frameworks"를 추가하는 코드를 찾아보세요.
     ![rpath-code-section](https://i.imgur.com/E94ZfFi.jpg)
     3. 이제 아래 이미지와 같이 Result 변수에 " -rpath @executable_path/Frameworks"를 추가하는 코드 바로 앞에 `Result += " -rpath /usr/lib/swift";`를 추가합니다.
     ![swift-library-linking-added](https://i.imgur.com/Xcopt2d.jpg)
7. 마지막으로 "CMD + B"를 사용하여 Visual Studio에서 수정된 솔루션을 빌드합니다.

## UE 4.18 버전을 사용할 경우,

UE 4.18 버전에선, build.cs 파일 내 명시된 "PublicSystemLibraries" API를 사용할 수 없습니다. 이로 인해, 추가적인 Unreal Build Tool 코드 수정이 필요합니다.

1. Unreal Build Toold 프로젝트 구조 내 UnrealBuildTool → Platform → IOS에서 IOSToolChain.cs 파일을 찾습니다.
2. IOSToolChain.cs 파일을 수정합니다.
    1. 먼저 iOSToolChain 클래스 내에 다음 Function을 추가해주세요.
        ```
        private string GetSdkPath()
        {
            ProcessStartInfo startInfo = new ProcessStartInfo
            {
                FileName = "/usr/bin/xcrun",
                Arguments = "--sdk iphoneos --show-sdk-path",
                UseShellExecute = false,
                RedirectStandardOutput = true,
                CreateNoWindow = true
            };

            using (Process process = Process.Start(startInfo))
            {
                using (StreamReader reader = process.StandardOutput)
                {
                    string result = reader.ReadToEnd();
                    process.WaitForExit();
                    return result.Trim();
                }
            }
        }
        ```
    2. 이후, 앞서 추가한 Result += " -rpath /usr/lib/swift"; 코드 라인 아래에 다음 코드를 추가하세요.
        ```
        string sdkPath = GetSdkPath();
        Result += " -L" + Path.Combine(sdkPath, "usr/lib/swift");
        Result += " -L" + string.Join("/", sdkPath.Split('/').Take(5)) + "/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/iphoneos";
        Result += " -L" + string.Join("/", sdkPath.Split('/').Take(5)) + "/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift-5.0/iphoneos";
        Result += " -L" + string.Join("/", sdkPath.Split('/').Take(5)) + "/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift-5.5/iphoneos";
        ```

이제 iOS용 Bidmad Unreal 플러그인을 구축할 준비가 되었습니다. 메인 가이드로 돌아가서 따라해주세요.

---

# Unreal Build Tool Modification Guide for iOS Build [EN]

In order to properly install Bidmad Plugin on iOS, please follow the instructions below.

1. Go to the folder /Users/Shared/Epic Games/UE_<YOUR_UNREAL_VERSION>/Engine/Source/Programs/UnrealBuildTool
2. Open UnrealBuildTool.csproj file using Visual Studio.
3. Inside the project structure, find XcodeProject.cs file, under UnrealBuildTool → ProjectFiles → Xcode.
4. Modify XcodeProject.cs file:
    1. In the XcodeProject.cs file, search for AppendLegacyTargetBuildConfiguration method.
    2. In the AppendLegacyTargetBuildConfiguration method, try to find a code that adds VALID_ARCHS and SUPPORTED_PLATFORMS build settings like image below. If multiple VALID_ARCHS and SUPPORTED_PLATFORMS are found, please make sure to modify the code section for iOS, not for the Mac.
    ![valid-archs-supported-platforms-section](https://i.imgur.com/cyrTVGQ.jpg)
    3. Now, add `Content.Append("\t\t\t\tALWAYS_EMBED_SWIFT_STANDARD_LIBRARIES = YES;" + ProjectFileGenerator.NewLine);` in between VALID_ARCHS and SUPPORTED_PLATFORMS settings codes like image below.
    ![always-embed-swift-added](https://i.imgur.com/IkCQedq.jpg)
5. Inside the project structure, find IOSToolChain.cs file, under UnrealBuildTool → Platform → IOS.
6. Modify IOSToolChain.cs file:
    1. In the IOSToolChain.cs file, search for GetLinkArguments_Global method.
    2. In the GetLinkArguments_Global method, try to find a code that adds " -rpath @executable_path/Frameworks" to Result variable like image below.
    ![rpath-code-section](https://i.imgur.com/E94ZfFi.jpg)
    3. Now, add `Result += " -rpath /usr/lib/swift";` just before the code that adds " -rpath @executable_path/Frameworks" to Result variable like image below.
    ![swift-library-linking-added](https://i.imgur.com/Xcopt2d.jpg)
7. Lastly, use "CMD + B" to build the modified solution on Visual Studio.

## If you are using UE 4.18 version,

In version UE 4.18, the "PublicSystemLibraries" API specified in the build.cs file is not available. This requires additional Unreal Build Tool code modifications.

1. Find the IOSToolChain.cs file in UnrealBuildTool → Platform → IOS in the Unreal Build Tool project structure.
2. Edit the IOSToolChain.cs file.
     1. First, add the following Function within the iOSToolChain class.
        ```
        private string GetSdkPath()
        {
            ProcessStartInfo startInfo = new ProcessStartInfo
            {
                FileName = "/usr/bin/xcrun",
                Arguments = "--sdk iphoneos --show-sdk-path",
                UseShellExecute = false,
                RedirectStandardOutput = true,
                CreateNoWindow = true
            };

            using (Process process = Process.Start(startInfo))
            {
                using (StreamReader reader = process.StandardOutput)
                {
                    string result = reader.ReadToEnd();
                    process.WaitForExit();
                    return result.Trim();
                }
            }
        }
        ```
     2. Afterwards, go to the previously added Result += " -rpath /usr/lib/swift"; code line, and add the following code below the line of code:
        ```
        string sdkPath = GetSdkPath();
        Result += " -L" + Path.Combine(sdkPath, "usr/lib/swift");
        Result += " -L" + string.Join("/", sdkPath.Split('/').Take(5)) + "/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/iphoneos";
        Result += " -L" + string.Join("/", sdkPath.Split('/').Take(5)) + "/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift-5.0/iphoneos";
        Result += " -L" + string.Join("/", sdkPath.Split('/').Take(5)) + "/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift-5.5/iphoneos";
        ```

Now, you are ready to build out the Bidmad Unreal Plugin for iOS. Please return to the main guide and follow along.
