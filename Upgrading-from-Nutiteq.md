# Upgrading from Nutiteq Maps SDK 3.x 

CARTO Mobile SDK is made on top of well-known and proven Nutiteq Maps SDK product (https://developer.nutiteq.com), which is used by hundreds of app developers and millions of end-users over about 10 years of history. Therefore the CARTO Mobile SDK version number starts with 4.0. If your app already uses Nutiteq SDK, then upgrading to CARTO SDK is quite simple, mostly only some name changes are needed.

## Breaking changes
### Android

* **Gradle (Maven) SDK ID** is different 

Nutiteq|CARTO
---|---
com.nutiteq:nutiteq-sdk:3.3.1@aar|com.carto:carto-mobile-sdk:snapshot@aar

* **Imports** are changed

Nutiteq|CARTO
---|---
import com.nutiteq.*;|import com.carto.*;

### iOS

* **CocoaPod** ID is different 

Nutiteq|CARTO
---|---
pod 'Nutiteq', '3.3.1'|coming soon

* **Imports** are changed

Nutiteq|CARTO
---|---
#import &lt;Nuti/Nuti.h&gt;|#import &lt;CartoMobileSDK/CartoMobileSDK.h&gt;

* **Class namespace** is NOT changed

Nutiteq|CARTO
---|---
NTMapView ...|NTMapView ...


### Xamarin
* NuGet ID is different 

Nutiteq|CARTO
---|---
https://www.nuget.org/packages/NutiteqMapsSDK/|https://www.nuget.org/packages/CartoMobileSDK.iOS and https://www.nuget.org/packages/CartoMobileSDK.Android

* **Imports** are changed

Nutiteq|CARTO
---|---
using Nutiteq.*;|using Carto.*;
