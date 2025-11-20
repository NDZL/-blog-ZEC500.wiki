# Deep Dive into the ZEC500 Developer's User Guide SampleApp: the wireless connection workflow

Welcome, developers! In this article, we’ll explore the ZebraDevs/ZEC500-DEV-UG-SampleApp repository—a comprehensive sample project that demonstrates the easiness of integrating a ZEC500 connection workflow into your line of business application.

<br>

## But - before you start - know the tools we've made available!

Before moving on and starting a code-level integration, I'd like to remind you what's already available to achieve the same goal.
- The `QR Code Generator (Demo App).apk` app (its icon on the launcher appears as "HCE") provides a way to generate a QR code for wireless connection to ZEC500 from a host device.  **<<< In this first blog's edition, I'll cover how to perform the same action programmatically, directly in your app.**
- The `com.zebra.wirelessconnect.*.apk` app runs instead on the host device and is used to frame/scan the QRcode generated on ZEC500 and is then used to begin and end the wireless connection workflow. **<<< In the meantime, we are working to also expose this feature through APIs!** Stay tuned!

<br>

## Generating the connection QRcode - Project Overview & Structure

The repository is organized into two main branches, each targeting a specific use case:

  _THE EMBEDDED-QRCODE USE CASE_
  - **zec500-embedded-qrcode-standalone-fvm** is the reference module. It is a standalone app that generates and displays QR codes and demonstrates device-friendly name discovery. This module utilizes the Fragment + ViewModel architecture, LiveData, and does not use overlay windows. 

  _THE OVERLAY-QRCODE USE CASE_
  - **zec500-overlay-service**  
  The core overlay service module. It provides the underlying Android Service that can draw overlays—such as QR codes—on top of any app. This is the foundation for any application or module that requires persistent overlays. Exposes two API sets: a Service Intent API and a Custom URI API. 
  - **zec500-overlay-app-kotlin**  
  A sample Kotlin consumer of the overlay service, demonstrating how to interact with and benefit from the overlay capabilities provided by the service module. Leverages both API sets exposed by the service.
  - **zec500-overlay-app-js**  
  A sample JavaScript consumer of the overlay service, exercising the Custom URI API.
  - **zec500-overlay-app-eb**  
  On top of the JavaScript path, with Zebra Enterprise Browser, you can even leverage its powerful Intent feature to trigger the connection QR Code.


<br>

## Key Features & Code Highlights for the _Embedded-QRCode_ case



### 1. WIFI P2P Device Friendly Name Discovery

This is the core feature enabling the connection between a host and ZEC500. A DeviceFriendlyNameDiscoverer starts creating instances of a 
`manager = (WifiP2pManager) context.getSystemService(context.WIFI_P2P_SERVICE);` and of a `channel = manager.initialize(context, getMainLooper(), null);`

Later, when e.g. a fragment gets created, ensure the logic calls in a sequence the two following methods

<img width="714" height="135" alt="image" src="https://github.com/user-attachments/assets/89f80688-90d9-4edd-a773-b3b8cb2df082" />

`initiateDiscovery()` is based on the the `manager.discoverPeers(...)` and implements a success/failure callback pattern. Be sure that WIFI radio is on, and that LOCATIONING SERVICES are on in order to successfully complete this step. Just granting the location permission to the app is not enough.

`requestDeviceInfo` offers the WIFI P2P Device Friendly Name in this way

```java
                manager.requestDeviceInfo(channel, new WifiP2pManager.DeviceInfoListener() {
                    @Override
                    public void onDeviceInfoAvailable(WifiP2pDevice wifiP2pDevice) {

                        if (wifiP2pDevice != null) {
                            wifiMacAddress = wifiP2pDevice.deviceAddress;
                            devName = wifiP2pDevice.deviceName;
                            Log.i("requestDeviceInfo", "DEVICE FRIENDLY NAME: "+devName + " WIFI-MAC: " + wifiMacAddress);
                            if (callback != null) {
                                callback.onDeviceInfoAvailable(devName);
                            }
                        }

                    }
                });
```

This feature is integrated into the UI via ViewModel and LiveData, so the user is always kept up-to-date.

For a broader WIFI P2P reference, visit https://developer.android.com/develop/connectivity/wifi/wifip2p

Also, ensure you have applied the configuration that switches the WIFI P2P feature on. Zebra provides such a configuration as part of the solution deliverables. Google rules require that the P2P feature be disabled out of the box.

---

### 2. QR Code Generation

Both the standalone app and overlay service generate QR codes using the ZXing library. Here’s how to accomplish the task:

```java
private Bitmap generateQrCode(String content) {
    QRCodeWriter qrCodeWriter = new QRCodeWriter();
    int width = 300, height = 400;
    BitMatrix bitMatrix = qrCodeWriter.encode(content, BarcodeFormat.QR_CODE, width, height);
    Bitmap bitmap = Bitmap.createBitmap(width, height, Bitmap.Config.RGB_565);
    for (int x = 0; x < width; x++)
        for (int y = 0; y < height; y++)
            bitmap.setPixel(x, y, bitMatrix.get(x, y) ? Color.BLACK : Color.WHITE);
    return bitmap;
}
```
In the standalone app, generated QR codes are simply displayed in the app’s UI, while in the overlay service, they are rendered in overlay windows visible atop all other apps.

If you need to adjust the QR code position on the screen, work on the activity/fragment layout.
For the QR code size and color, the above code offers enough freedom degrees to set _width_ and _height_ and the pixel colors.

---

### 3. Standalone App Architecture

The `zec500-embedded-qrcode-standalone-fvm` module is a showcase of clean Android architecture without overlays. It follows the MVVM (Model-View-ViewModel) pattern: Fragments interact with a ViewModel that holds all UI-related data and state using LiveData. User actions—such as generating a QR code or discovering the device name—are handled through the ViewModel, ensuring a clear separation between the UI and business logic. LiveData observers in the Fragment automatically update the UI when the state changes (for example, when a new QR code bitmap is generated or when device info is discovered). This design makes the app robust, scalable, and easy to test, while also providing a smooth and reactive user experience.

---

### 4. Standalone app screenshots

This is how the QR code appears in the same fragment as the button that triggered its creation

<img width="651" height="371" alt="image" src="https://github.com/user-attachments/assets/d832e72a-8726-48d9-b365-a76386816279" />

Below is a frame from a running video with the QR code printed on top of it. This is a typical use case for ZEC500: while in standby, it acts as a signage tool. At some point, anyone with the proper device frames the QR code and initiates a remote wireless screen casting.

<img width="652" height="363" alt="image" src="https://github.com/user-attachments/assets/323a6c6a-09ef-42e6-87c7-d41684acf06b" />

<br>

<br>


## Key Features & Code Highlights for the _Overlay-QRCode_ case

### 1. Overlay Service Architecture

The `zec500-overlay-service` module is pivotal—it implements an Android foreground service capable of displaying overlay windows. The overlay app module demonstrates how to consume this service, making it easy to add overlay functionality to other projects.

Key architectural features include:

- **Extending the Service interface**: The `onStartCommand` method is designed to get invoked whenever a `startService` or `startForegroundService` is called with the proper intent setting.
- **Exposing an Intent API**: The intent sent to the service includes one or more Actions. At the time of writing this first blog's version (July 2025), the service sample code manages
  - ACTION_SHOW_QR: to trigger the QR code pop up
  - ACTION_SET_CAPTION_TEXT: to set the a text below the QR code image
  - ACTION_HIDE_QR: to stop displaying the QR code
  - ACTION_SET_TRANSPARENT_BACKGROUND: to manage the QR code background

  The sample can, of course, be enriched with whatever API you need.

- **Exposing a Custom URI API**: This is another way to interact with the service; it is convenient for managing the calls in terms of URI resolution. For this, the service defines a proprietary schema `zec500://` and host `scan-to-pair`. You can adjust it working in the [service Manifest](https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp/blob/master/zec500-overlay-service/src/main/AndroidManifest.xml).

  Since the Custom URI definition requires an Activity to be started when the call matches the schema, a specific, transparent activity [MITMActivity](https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp/blob/master/zec500-overlay-service/src/main/java/com/zebra/zec500_overlay_service/MITMActivity.java) has been defined. That file defines a list of APIs similar to those offered via Intents.

  For example:
    - This call `zec500://scan-to-pair?SHOW_QR&SET_CAPTION_TEXT=HelloChrome!` invokes the Overlay Service, commanding the QR code to be displayed and to use a specific string as the caption.

- **Managing the Overlay**: That requires the code to interact with the `windowManager` to add or remove the floating view, which contains the QR code. Note that the sample code makes the overlay semi-transparent and displaceable by dragging it. Also, note that the service needs to be granted the `Display over other apps` permission.

- **WIFI P2P Management**: Refer to the standalone app for details.


---

### 2. Consuming the overlay service with Kotlin

  The Kotlin overlay consumer is capable of leverage both service's API sets
  - The Intent interface is used like this, when the required action is `ACTION_SHOW_QR`

       <img width="544" height="213" alt="image" src="https://github.com/user-attachments/assets/e73e6158-c1e7-4e89-95e3-d692df12f3fc" />

      - It is important to note that the consumer app also declares in its AndroidManifest.xml the intention to query an external service. This is mandatory starting API level 30.
    
        <img width="582" height="114" alt="image" src="https://github.com/user-attachments/assets/f6ac01b3-5425-4e9b-8232-6d23c42e6a86" />

  - The same app is capable of invoking a service action through the Custom URI API set. Here is a code snippet for that
    
     <img width="803" height="139" alt="image" src="https://github.com/user-attachments/assets/c93edef3-9d89-48a5-8f49-c4d9ad500a55" />

     Note that an _Activity_ is launched to resolve that URI. That activity then turns the request in terms of an Intent API call
     
     <img width="556" height="230" alt="image" src="https://github.com/user-attachments/assets/b60c42f4-9c6b-4e74-87e1-74c7a1609197" />


---

### 3. Consuming the overlay service with JavaScript

  In this case, only the Custom URI method can be leveraged to access the service. Browser security features only allow URI redirections following a user's interaction with the application. So, pressing a button is ok and will display the QRCode.

Here is code linked to a button: it simply assigns the custom URI to a frame's _src_ field. ([Full code here](https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp/blob/master/zec500-overlay-app-js/zec500-pairingQrCode-CustomURI.html))
  
<img width="664" height="266" alt="image" src="https://github.com/user-attachments/assets/20ce0291-e9fe-4049-91d9-eb9658f9bca3" />

an its effect on a Zebra ZEC500 running Android 14 and Chrome v131; note (right side picture) that since the overlay comes from a service, it is displayed on top of any other app or launcher

<img width="350" height="260" alt="image" src="https://github.com/user-attachments/assets/92e29c91-04b2-4662-9fc8-6d7e141ac3ad" /> 
<img width="350" height="260" alt="image" src="https://github.com/user-attachments/assets/3d1b3f3a-ca23-4f9d-a80f-349ace6e204f" />






But trying to achieve the same goal from an automated method (a timer or on windows events) leads to a navigation blocking.

  <img width="576" height="98" alt="image" src="https://github.com/user-attachments/assets/283a903c-0c76-413b-9321-6a7bff63c59d" />


---

### 4. Consuming the overlay service with Zebra Enterprise Browser (EB)

If you found the JavaScript solution to be compact and easily implementable, you'll be surprised by EB's capabilities: with a one-line command, the connecting QR Code can be triggered! 

Here is how:

`<button onclick="EB.Intent.send({intentType: EB.Intent.START_ACTIVITY, action: 'android.intent.action.VIEW', categories: ['android.intent.category.BROWSABLE'],  uri:'zec500://scan-to-pair?SHOW_QR' })">Show QR Code via START ACTIVITY and CUSTOM URI</button>`

Such a solution leverages EB's capability to send Intents, and the fact that a specific _uri_ field is available. Also, note that a _start activity_ method is used, because - as explained in a previous paragraph - the service manages the custom Uri through a transparent Activity.

---

## About the display size and orientation

  Refer to this piece [Developing for Large Screens/slide #10+](https://www.zebra.com/content/dam/zebra_dam/en/presentation/customer-facing/zebra-devcon2023-presentation-customer-facing-workstation-connect-nicola-de-zolt-en-us.pdf)  to learn more about designing your application for different display sizes and orientations, after Google's recommendations.


---

## About using multiple displays

Wireless Workstation Connect can be used in conjunction with ZEC500 and TD50. In this case, TD50 acts as a secondary display (refer to the ZEC500 documentation about how to connect it), and you can leverage it for use cases designed to split an application to work on two displays. You might find [my work on multiple displays](https://github.com/ZebraDevs/KC50-TD50-EXERCISER) useful. 

---

## Conclusion

ZebraDevs/ZEC500-DEV-UG-SampleApp is a practical, modular example of how to build both standalone and overlay-driven Android apps featuring QR codes and device discovery. Whether you need a simple QR generator or a robust overlay service foundation, this repo is an excellent starting point.

**Explore the code:** [ZebraDevs/ZEC500-DEV-UG-SampleApp on GitHub](https://github.com/ZebraDevs/ZEC500-DEV-UG-SampleApp)

v1.3
