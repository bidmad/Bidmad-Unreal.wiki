# BidmadPlugin C++ Code Sample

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
void OnInterstitialFailAd(const FString& zoneId);
UFUNCTION()
void OnInterstitialCloseAd(const FString& zoneId);
```

- Class.cpp File
```
////1. interstitial init
interstitial = NewObject<UInterstitialInterface>();
interstitial->InitInterstitial("Android ZoneId", "iOS ZoneId");

////2. Callback Setting(Option)
interstitial->OnLoadDelegate.BindDynamic(this, &ACppTestBlock::OnInterstitialLoadAd);
interstitial->OnShowDelegate.BindDynamic(this, &ACppTestBlock::OnInterstitialShowAd);
interstitial->OnFailDelegate.BindDynamic(this, &ACppTestBlock::OnInterstitialFailAd);
interstitial->OnCloseDelegate.BindDynamic(this, &ACppTestBlock::OnInterstitialCloseAd);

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

void ACppTestBlock::OnInterstitialFailAd(const FString& zoneId){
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
void OnRewardFailAd(const FString& zoneId);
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
reward->OnLoadDelegate.BindDynamic(this, &ACppTestBlock::OnRewardLoadAd);
reward->OnShowDelegate.BindDynamic(this, &ACppTestBlock::OnRewardShowAd);
reward->OnFailDelegate.BindDynamic(this, &ACppTestBlock::OnRewardFailAd);
reward->OnCloseDelegate.BindDynamic(this, &ACppTestBlock::OnRewardCloseAd);
reward->OnCompleteDelegate.BindDynamic(this, &ACppTestBlock::OnRewardComplete);
reward->OnSkipDelegate.BindDynamic(this, &ACppTestBlock::OnRewardSkip);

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

void ACppTestBlock::OnRewardFailAd(const FString& zoneId){
}

void ACppTestBlock::OnRewardCloseAd(const FString& zoneId){
}

void ACppTestBlock::OnRewardComplete(const FString& zoneId){
}

void ACppTestBlock::OnRewardSkip(const FString& zoneId){
}
```