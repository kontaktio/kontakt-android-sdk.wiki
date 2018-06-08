This document will navigate you through all steps required to add custom payload parsers. Our SDK provides possibility to add as many parser as you want so it can cooperate with existing ones without any problems.

# Step 1: Adding the SDK dependency to your project
First step is pretty straightforward, just add following dependency to your `*myapplication*/app/build.gradle` file:

``` Java
dependencies {
    compile 'com.kontaktio:sdk:{version}'
}
```
The latest SDK version can be checked on [GitHub](https://github.com/kontaktio/kontakt-android-sdk)

# Step 2: Permissions
Interacting with beacons requires following permissions for different aspects of library:

``` XML
<uses-permission android:name="android.permission.BLUETOOTH"/>
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

With the latest release of Android called Marshmallow, the permission system has changed significantly. Starting a Bluetooth Low Energy scan requires permission from Location group.

As a result of that one of the following permissions is required:

``` XML
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```

# Step 3: Registering Service
Enable the SDK Proximity Service in the application section of the manifest:

``` XML
<service android:name="com.kontakt.sdk.android.ble.service.ProximityService" android:exported="false"/>
```

# Step 4: Providing API key
The Kontakt.io SDK may be initialized in two ways:
* Static initialization
* Dynamic initialization

Providing valid API Key is essential for scanning shuffled beacons.

## Static initialization
1. Have your `Application` extend its 'onCreate()' method and include the following initialization code from our SDK:

``` Java
public class App extends Application {
  @Override
  public void onCreate() {
    super.onCreate();
    KontaktSDK.initialize(this);
  }
}
```

2. Put your API key in **AndroidManifest.xml**:

``` XML
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
 package="io.kontakt.myapplication" >
    ...

    <application ...>
        ...
       <meta-data
               android:name="kontakt.io.API_KEY"
               android:value="@string/kontakt_io_api_key" />
    </application>
</manifest>
```

3. Create string resource in **values.xml** file:

``` XML
<resources>
    <string name="kontakt_io_api_key">YOUR API KEY</string>
</resources>
```

## Dynamic initialization
Alternatively, you can initialise the Kontakt.io SDK dynamically by passing the API key directly as a `String` parameter.

Please, notice also that there is no requirement to include the API key in the AndroidManifest.xml.

``` Java
public class App extends Application {
   @Override
   public void onCreate() {
       super.onCreate();
       KontaktSDK.initialize("YOUR API KEY");
   }
}
```

# Step 4: Adding custom payload parser
This section will show you how to add custom payload parser. At the end, there is sample code attached which consists of smaller pieces of code explained step by step.

## Initialize and configure Proximity Manager
Scanning is performed with default configuration, regions and filters by `ProximityManager` component. You can configure it whatever you want - more here: [Proximity Manager Usage](https://developer.kontakt.io/android-sdk/quickstart/#basic-usage)

Let's instantiate `ProximityManager` at first and set listener which is notified every time new secure profile is discovered:

``` Java
// Create proximity manager instance
final ProximityManager proximityManager = ProximityManagerFactory.create(this);

// Set custom secure profile listener
proximityManager.setSecureProfileListener(new SimpleSecureProfileListener() {
  @Override
  public void onProfileDiscovered(ISecureProfile profile) {
    Log.i(TAG, "Discovered secure profile: " + profile);
  }
});
```

## Parsing payload 
Okay, now it's time to for the most important part which is of course adding new parser. We can use two methods here - `secureProfilePayloadResolver(resolver)` and `secureProfilePayloadResolvers(resolvers)`: 

``` Java
// Add single custom parser for specified payload
proximityManager.configuration().secureProfilePayloadResolver(new CustomPayloadResolver());

// Or specify more of them 
proximityManager.configuration().secureProfilePayloadResolvers(
  Arrays.asList(new CustomPayloadResolver1(), new CustomPayloadResolver2())
);
```

The resolvers above must be implemented by ourself. It contains logic of how to parse different payloads properly. Every payload resolver is connected with unique Payload ID, which is single byte value. So for now let's define our class by extending `PayloadResolver`:

**Important:**
> For Crypto V2 `PAYLOAD_ID` should be equals to `0x04`

``` Java
class CustomPayloadResolver extends PayloadResolver {
  // Payload ID is used internally in SDK to know which parser should be used
  private static final byte PAYLOAD_ID = 0x11;

  public CustomPayloadResolver() {
    super(PAYLOAD_ID);
  }

  @Override
  public void resolve(FramePayload payload) {
    // Do your parsing stuff
    final SecureProfile secureProfile = parsePayload(payload);

    // Remember to invoke this method at the end - otherwise you won't receive callback
    onPayloadResolved(secureProfile);
  }
}
```

The crucial point here is to parse incoming data properly. `FramePayload` contains all frames data. Let's assume that we can extract required properties from scan response data:

``` Java
private SecureProfile parsePayload(final FramePayload payload) {
  // You can extract bytes from specified frame - scan response in this case
  byte[] bytes = payload.getData(FrameDataType.SCAN_RESPONSE_SERVICE_DATA);
  
  // parse bytes and instantiate profile with result values
  final String uniqueId = parseUniqueId(bytes);
  final String name = parseName(bytes);
  final String firmware = parseFirmware(bytes);
  
  // Populate secure profile with parsed values
  final SecureProfile parsedSecureProfile = new SecureProfile.Builder()
                                                  .uniqueId(uniqueId)
                                                  .name(name)
                                                  .firmwareRevision(firmware)
                                                  .build();

  return parsedSecureProfile;
}
```

Methods `parseUniqueId`, `parseName`, `parseFirmware` (you can choose another method names) should contain logic of extracting values from specified range of bytes. 

## Sample code

``` Java
// Initialize SDK at first
KontaktSDK.initialize("YOUR_API_KEY");

// Create proximity manager instance
final ProximityManager proximityManager = ProximityManagerFactory.create(this);

// Add custom parser for specified payload
proximityManager.configuration().secureProfilePayloadResolver(new CustomPayloadResolver());

// Set custom secure profile listener
proximityManager.setSecureProfileListener(new SimpleSecureProfileListener() {
  @Override
  public void onProfileDiscovered(ISecureProfile profile) {
    Log.i(TAG, "Discovered secure profile: " + profile);
  }
});

final class CustomPayloadResolver extends PayloadResolver {

  // Payload ID is used internally in SDK to know which parser should be used
  private static final byte PAYLOAD_ID = 0x11;

  public CustomPayloadResolver() {
    super(PAYLOAD_ID);
  }

  @Override
  public void resolve(FramePayload payload) {
    // Do your parsing stuff
    final SecureProfile secureProfile = parsePayload(payload);

    // Remember to invoke this method at the end - otherwise you won't receive callback
    onPayloadResolved(secureProfile);
  }

  private SecureProfile parsePayload(final FramePayload payload) {
    // You can extract bytes from specified frame - scan response in this case
    byte[] bytes = payload.getData(FrameDataType.SCAN_RESPONSE_SERVICE_DATA);
  
    // parse bytes and instantiate profile with result values
    final String uniqueId = parseUniqueId(bytes);
    final String name = parseName(bytes);
    final String firmware = parseFirmware(bytes);
  
    // Populate secure profile with parsed values
    final SecureProfile parsedSecureProfile = new SecureProfile.Builder()
                                                    .uniqueId(uniqueId)
                                                    .name(name)
                                                    .firmwareRevision(firmware)
                                                    .build();

    return parsedSecureProfile;
  }

}
```