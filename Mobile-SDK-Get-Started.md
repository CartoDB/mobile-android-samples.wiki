# Mobile SDK Get Started

This is a basic guide how to get started with CARTO Mobile SDK for Android.

## Create mobile app
* Use Android Studio to create new app. Just use any app type you like, and target it for any API level you need (as long as it is not below 11).
* As minimum you need INTERNET permission for your app.

## 3. Create license key for your app
* The demo sample app already includes license key - if you just use it, then it works out of the box
* For your own app or new app take a note of the app ID of your app - this was given in previous step. It is in AndroidManifest.XML file, usually something something in com._yourcompany.yourapp_ format
* Open carto.com and go to **Settings > Your API Keys**. You should find **Mobile Apps** tab, where you can add new apps. Note: if you do not see it, contact mobile-support@carto.com to have the key.
* Add new app, select _Android_ as type and provide your app id from AndroidManifest.xml. This will generate you License Key what you need for your code


## Add CARTO Mobile SDK to your app project.

Download SDK from [sdk4-android-snapshot-latest.zip](https://nutifront.s3.amazonaws.com/sdk_snapshots/sdk4-android-snapshot-latest.zip)

Currently the simplest way would be to create **libs/** folder, and copy **carto-mobile-sdk-snapshot.aar** over there. Then make sure in _build.gradle_ that this file has following added:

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


