# Upgrading from Nutiteq Maps SDK 3.x 


In most part the upgrade from Nutiteq SDK 3.x to CARTO Mobile SDK 4.0 is straightforward:

* The name of the library is now _carto-mobile-sdk.jar/.aar_, while the name of the native component of the library is _libcarto_mobile_sdk.so_

* Classes _*com.nutiteq.*_ are renamed to corresponding _com.carto.*_ classes
* Classes with _Nutiteq_ prefix are renamed to classes with _Carto_ prefix
* _com.nutiteq.wrappedcommons.*_ classes are moved to other modules. For example, _com.nutiteq.wrappedcommons.MapPosVector_ is now _com.carto.core.MapPosVector_ (in the same package as _com.carto.MapPos_)
* _com.nutiteq.wrappedcommons.UnsignedCharVector_ is replaced with _com.carto.core.BinaryData_, which provides better interop support with Java byte arrays
* When creating bitmaps, Nutiteq SDK required hard to explain 'power-of-two' flag. This flag is removed from CARTO Mobile SDK and the APIs are simpler.
* _LineStyleBuilder.setLineJointType_ is renamed to _LineStyleBuilder.setLineJoinType_, and the corresponding enums are also renamed.
* _UTFGridRasterTileLayer_ is removed from the SDK, UTF grid functionality is integrated into base _TileLayer_ class.

Non-trivial changes:

* _com.nutiteq.ui.MapEventListener_ functionality is split between 2 classes: _com.carto.ui.MapEventListener_ and _com.carto.layers.VectorElementEventListener_. The instance of _VectorElementEventListener_ must be attached to the _VectorLayer_ that should receive events about clicks on its vector elements, while the instance of _MapEventListener_ only receives general map-related events.

* CARTO Mobile SDK uses exceptions where appropriate (and often Java checked exceptions), while Nutiteq SDK only logged in case of errors and did not notify the application about errors. For example, when instantiating _CartoPackageManager_, _IOExceptions_ may be thrown if SDK fails to create or open the specified package database folder.

* Vector element metadata can hold any structured type in CARTO Mobile SDK and is not limited to strings, as in Nutiteq SDK. _com.carto.core.Variant_ class is used to hold the meta data that can be read from JSON or serialized into JSON.

* Creating _MBVectorTileDecoder_ requires few additional steps:

```
BinaryData styleBinary = AssetUtils.loadAsset("nutibright.zip");
CompiledStyleSet styleSet = new CompiledStyleSet(new ZippedAssetPackage(styleBinary));
VectorTileDecoder decoder = new MBVectorTileDecoder(styleSet);
```

While the same code in Nutiteq SDK looked like this:

```
UnsignedCharVector styleBytes = AssetUtils.loadAsset("nutibright.zip");
MBVectorStyleSet styleSet = new MBVectorStyleSet(styleBytes);
VectorTileDecoder decoder = new MBVectorTileDecoder(styleSet);
```

* There are lots additional of minor tweaks and cleanups in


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
