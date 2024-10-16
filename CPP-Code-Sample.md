# BidmadPlugin C++ Code Sample

## InitializeSdk Sample Code
- Class.h File
```
////1. include header file
#include "CommonInterface.h"

////2. declare the common interface and function
UPROPERTY()
class UCommonInterface* CommonInterface;
​
UFUNCTION()
void OnSdkInitialized(bool bIsInitialized);
```

- Class.cpp File
```
CommonInterface = NewObject<UCommonInterface>();

FString AndroidAppDomain = "your_android_app_domain";
FString IosAppDomain = "your_ios_app_domain";

CommonInterface->InitializeSdkCallback.BindDynamic(this, &Class::OnSdkInitialized);
CommonInterface->InitializeSdkWithCallback(AndroidAppDomain, IosAppDomain);

void Class::OnSdkInitialized(bool bIsInitialized)
{
    if (bIsInitialized)
    {
        UE_LOG(LogTemp, Warning, TEXT("The SDK is successfully initialized"));
        // You can now load ads.
    }
    else
    {
        UE_LOG(LogTemp, Warning, TEXT("The SDK is not initialized"));
        // You cannot load ads. Please check your app domain.
    }
}
```

- If you wish to call initializeSdk method without callbacks, use the following API.
```
CommonInterface = NewObject<UCommonInterface>();

FString AndroidAppDomain = "your_android_app_domain";
FString IosAppDomain = "your_ios_app_domain";

CommonInterface->InitializeSdk(AndroidAppDomain, IosAppDomain);
```

## Interstitial Sample Code

- Class.h File
```
////1. interstitial h file include
#include "InterstitialInterface.h"

////2. interstitial class & callback declare
UPROPERTY()
class UInterstitialInterface* interstitial;

UFUNCTION()
void OnInterstitialLoadAd(const FString& zoneId);
UFUNCTION()
void OnInterstitialShowAd(const FString& zoneId);
UFUNCTION()
void OnInterstitialFailAd(const FString& zoneId, const FString& errorReason);
UFUNCTION()
void OnInterstitialCloseAd(const FString& zoneId);
```

- Class.cpp File
```
////1. interstitial init
interstitial = NewObject<UInterstitialInterface>();
interstitial->InitInterstitial("Android ZoneId", "iOS ZoneId");

////2. Callback Setting(Option)
interstitial->OnLoadDelegate.BindDynamic(this, &Class::OnInterstitialLoadAd);
interstitial->OnShowDelegate.BindDynamic(this, &Class::OnInterstitialShowAd);
interstitial->OnFailDelegate.BindDynamic(this, &Class::OnInterstitialFailAd);
interstitial->OnCloseDelegate.BindDynamic(this, &Class::OnInterstitialCloseAd);

////3. Ad Load
interstitial->Load();

////4. Ad Show
if(interstitial->IsLoaded()){
    interstitial->Show();
}

////5. Callback Definition(Option)
void ACppTestBlock::OnInterstitialLoadAd(const FString& zoneId){
}

void ACppTestBlock::OnInterstitialShowAd(const FString& zoneId){
}

void ACppTestBlock::OnInterstitialFailAd(const FString& zoneId, const FString& errorReason){
}

void ACppTestBlock::OnInterstitialCloseAd(const FString& zoneId){
}

```

## Reward Sample Code

- Class.h File
```
////1. reward h file include
#include "RewardInterface.h"

////2. reward class & callback declare
UPROPERTY()
class URewardInterface* reward;

UFUNCTION()
void OnRewardLoadAd(const FString& zoneId);
UFUNCTION()
void OnRewardShowAd(const FString& zoneId);
UFUNCTION()
void OnRewardFailAd(const FString& zoneId, const FString& errorReason);
UFUNCTION()
void OnRewardCloseAd(const FString& zoneId);
UFUNCTION()
void OnRewardComplete(const FString& zoneId);
UFUNCTION()
void OnRewardSkip(const FString& zoneId);
```

- Class.cpp File
```
////1. reward init
reward = NewObject<URewardInterface>();
reward->InitReward("Android ZoneId", "iOS ZoneId");

////2. Callback Setting(Option)
reward->OnLoadDelegate.BindDynamic(this, &Class::OnRewardLoadAd);
reward->OnShowDelegate.BindDynamic(this, &Class::OnRewardShowAd);
reward->OnFailDelegate.BindDynamic(this, &Class::OnRewardFailAd);
reward->OnCloseDelegate.BindDynamic(this, &Class::OnRewardCloseAd);
reward->OnCompleteDelegate.BindDynamic(this, &Class::OnRewardComplete);
reward->OnSkipDelegate.BindDynamic(this, &Class::OnRewardSkip);

////3. Ad Load
reward->Load();

////4. Ad Show
if(reward->IsLoaded()){
    reward->Show();
}

////5. Callback Definition(Option)
void ACppTestBlock::OnRewardLoadAd(const FString& zoneId){
}

void ACppTestBlock::OnRewardShowAd(const FString& zoneId){
}

void ACppTestBlock::OnRewardFailAd(const FString& zoneId, const FString& errorReason){
}

void ACppTestBlock::OnRewardCloseAd(const FString& zoneId){
}

void ACppTestBlock::OnRewardComplete(const FString& zoneId){
}

void ACppTestBlock::OnRewardSkip(const FString& zoneId){
}
```
