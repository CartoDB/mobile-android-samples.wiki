# Upgrading from Nutiteq Maps SDK 3.x 

CARTO Mobile SDK is made on top of well-known and proven Nutiteq Maps SDK product (https://developer.nutiteq.com), which is used by hundreds of app developers and millions of end-users over about 10 years of history. Therefore the CARTO Mobile SDK version number starts with 4.0. If your app already uses Nutiteq SDK, then in the most part the upgrade from Nutiteq SDK 3.x to CARTO Mobile SDK 4.0 is straightforward:

## Simple changes

* The **name of the library** is now _carto-mobile-sdk.jar/.aar_, while the name of the native component of the library is _libcarto_mobile_sdk.so_. This can be imported with Gradle/Maven config: `com.carto:carto-mobile-sdk:snapshot@aar`

* Classes _*com.nutiteq.*_ are renamed to corresponding _com.carto.*_ classes.
* Classes with _Nutiteq_ prefix are renamed to classes with _Carto_ prefix.
* _com.nutiteq.wrappedcommons.*_ classes are moved to other modules. For example, _com.nutiteq.wrappedcommons.MapPosVector_ is now _com.carto.core.MapPosVector_ (in the same package as _com.carto.MapPos_).
* _com.nutiteq.wrappedcommons.UnsignedCharVector_ is replaced with _com.carto.core.BinaryData_, which provides better interop support with Java byte arrays.
* When creating **bitmaps**, Nutiteq SDK required hard to explain 'power-of-two' flag. This flag is removed from CARTO Mobile SDK and the APIs are simpler.
* _LineStyleBuilder.setLineJointType_ is renamed to _LineStyleBuilder.setLineJoinType_, and the corresponding enums are also renamed.
* _UTFGridRasterTileLayer_ is removed from the SDK, UTF grid functionality is integrated into base _TileLayer_ class.

## Non-trivial changes

* _com.nutiteq.ui.MapEventListener_ functionality is now split between 2 classes: _com.carto.ui.MapEventListener_ and _com.carto.layers.VectorElementEventListener_. The instance of _VectorElementEventListener_ must be attached to the _VectorLayer_ that should receive events about clicks on its vector elements, while the instance of _MapEventListener_ only receives general map-related events. The following custom listener in Nutiteq SDK

```
public class MyMapEventListener extends MapEventListener {
  @Override
  public void onMapMoved() {
    ...
  }

  @Override
  public void onMapClicked(MapClickInfo mapClickInfo) {
    ...
  }

  @Override
  public void onVectorElementClicked(VectorElementsClickInfo vectorElementsClickInfo) {
    ...
  }
}
```

should be split into 2 classes in CARTO Mobile SDK:

```
public class MyMapEventListener extends MapEventListener {
  @Override
  public void onMapMoved() {
    ...
  }

  @Override
  public void onMapClicked(MapClickInfo mapClickInfo) {
    ...
  }
}
```

```
public class MyVectorElementEventListener extends VectorElementEventListener {
  @Override
  public boolean onVectorElementClicked(VectorElemensClickInfo vectorElementClickInfo) {
    ...
    return true; // NOTE the return value; if true, then the click is handled, otherwise passed to the next element.
  }
}
```

* CARTO Mobile SDK uses **exceptions** where appropriate (and often Java checked exceptions), while Nutiteq SDK only logged in case of errors and did not notify the application about errors. For example, when instantiating _CartoPackageManager_, _IOExceptions_ may be thrown if SDK fails to create or open the specified package database folder.

* Screenshot capture method _captureRendering_ has moved from _MapView_ class to _MapRenderer_ class. The following snippet can be used in CARTO Mobile SDK:

```
mapView.getMapRenderer().captureRendering(new RendererCaptureListener() {
  @Override
  public void onMapRendered(Bitmap bitmap) {
    ...
  }
});
```

* **Vector element Metadata** can now hold any structured type in CARTO Mobile SDK and is not limited to strings, as in Nutiteq SDK. _com.carto.core.Variant_ class must be now used to hold the metadata that can be read from JSON or serialized into JSON. To convert string-based metadata to _Variant_: `Variant v = new Variant("string metadata")`. To read string from _Variant_: `String str = v.getString()`.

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

* There are lots additional of minor tweaks and cleanups, changes should be quite simple. No features have been removed.

