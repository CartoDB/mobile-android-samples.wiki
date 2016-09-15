# Upgrading from Nutiteq Maps SDK 3.x 

CARTO Mobile SDK is made on top of well-known and proven Nutiteq Maps SDK product (https://developer.nutiteq.com), which is used by hundreds of app developers and millions of end-users over about 10 years of history. Therefore the CARTO Mobile SDK version number is 4.0. If your app already uses Nutiteq SDK, then upgrading to CARTO SDK is quite simple

## Breaking changes
* SDK ID is different, so to include it depending on platform:

Platform|Nutiteq|CARTO
---|---|---
**Android Gradle ID**|com.nutiteq:nutiteq-sdk:3.3.1@aar|com.carto:carto-mobile-sdk:snapshot@aar
**iOS Cocoapod**|pod 'Nutiteq', '3.3.1'|coming soon
**Xamarin NuGet**|https://www.nuget.org/packages/NutiteqMapsSDK/|https://www.nuget.org/packages/CartoMobileSDK.iOS and https://www.nuget.org/packages/CartoMobileSDK.Android

* Package import names are changed

Platform|Nutiteq|CARTO
---|---|---
**Android Java**|import com.nutiteq.*;|import com.carto.*;
**iOS Objective-C**|#import &lt;Nuti/Nuti.h&gt;|#import &lt;CartoMobileSDK/CartoMobileSDK.h&gt;
**Xamarin C#**|using Nutiteq.*;|using Carto.*;


