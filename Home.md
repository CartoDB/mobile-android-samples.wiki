# Mobile SDK Get Started

This is a basic guide how to get started with CARTO Mobile SDK. It is made for a common use case: you have some map-based data what you want to visualize on mobile map. Then you may have some specific interactions with your map view.


Steps in short:

1. Upload your data to carto.com, create a map visualization (optional)
2. Create minimal mobile app
3. Create a license key for your app in carto.com keys management
4. Add CARTO Mobile SDK to your app as dependency
4. Add CARTO MapView to your app
5. Configure map using viz.json of your CARTO visualization (optional)
6. Add additional data: pins, user location etc to the map
7. Download base map offline

## 1. Upload your data to CARTO
* Open http://carto.com, create new account there, or sign in with existing one
* If you want to show your existing data, then import your map data to carto.com Editor/Builder.
* Then create new Map. You can use various thematic maps, or just set colors and other styles for your map. See how the map works on web. In fact you can use exactly same map image in web and mobile.
* Finally click Share map, and in this page you will get a URL ending with viz.json, same what is used in Carto.js also.

## 2. Create mobile app
* Use Android Studio to create new app. Just use any app type you like, and target it for any API level you need (as long as it is not below 11).
* As minimum you need INTERNET permission for your app.

## 3. Create license key for your app
* The demo sample app already includes license key - if you just use it, then it works out of the box
* For your own app or new app take a note of the app ID of your app - this was given in previous step. It is in AndroidManifest.XML file, usually something something in com._yourcompany.yourapp_ format
* Open carto.com and go to **Settings > Your API Keys**. You should find **Mobile Apps** tab, where you can add new apps.
* Add new app, select _Android_ as type and provide your app id from AndroidManifest.xml. This will generate you License Key what you need for your code


## 4. Add CARTO Mobile SDK to your app project.

Currently the simplest way would be to create **libs/** folder, and copy **carto-mobile-sdk.aar** over there. Then make sure in _build.gradle_ that this file has following added:

```groovy
allprojects {
    repositories {
        flatDir {
            dirs 'libs'
        }
    }
}

dependencies {
    compile(name:'carto-mobile-sdk', ext:'aar')
}
```

## 5. Add MapView to your app.

* Add com.carto.MapView in layout.xml, as visual element:
```xml
    <com.carto.ui.MapView android:id="@+id/map_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```

Add minimal code in Java side to configure the object:

```java
 // 0. The initial step: register your license. This must be done before using MapView!
 // You can get your free/commercial license from: http://carto.com
 // The license string used here is intended only for Carto Mobile SDK demos and WILL NOT WORK with other apps!
 MapView.registerLicense("YOUR_LICENSE_CODE", getApplicationContext());

 // 1. Basic map setup
 // Create map view from layout
 setContentView(R.layout.activity_main);
 mapView = (MapView) this.findViewById(R.id.map_view);
 
 // 2. Add base map
 CartoOnlineVectorTileLayer baseLayer = new CartoOnlineVectorTileLayer("nutiteq.osm", new ZippedAssetPackage(AssetUtils.loadAsset("nutibright-v3.zip")));
 mapView.getLayers().add(baseLayer);


 // 3. Set default location and zoom
mapView.setFocusPos(baseProjection.fromWgs84(new MapPos(13.38933, 52.51704)), 0); // berlin
mapView.setZoom(2, 0);
```

## Additional materials

Mobile SDK API Reference for Android: see _javadoc_ folder inside SDK .zip folder or on-line here: http://cartodb.github.io/mobile-android-samples/

We have sample apps for all major mobile platforms:

* Android: https://github.com/CartoDB/mobile-android-samples 
* iOS: https://github.com/CartoDB/mobile-ios-samples 
* .NET for Xamarin (Android, iOS) and Windows Phone 10: https://github.com/CartoDB/mobile-dotnet-samples 

