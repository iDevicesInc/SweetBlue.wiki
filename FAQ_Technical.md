### Do you have a general FAQ? This stuff is too technical.
[Yes!](FAQ_General)

### SweetBlue looks great and all but I'm still having trouble connecting and staying connected...what can I do?
There are dozens of variables involved with achieving and maintaining a stable connection, many of which are outside of SweetBlue's control. Your best best is to exhaustively go through our [Troubleshooting](Troubleshooting) steps and see if anything helps.

### Are Java Docs hosted somewhere?
http://idevicesinc.com/sweetblue/docs/api/

### Does SweetBlue cleanly handle multiple device connections simultaneously?
Yes, this was one of the primary purposes for its creation.

### What happens when my app is backgrounded?
If you're connected to a device the Android operating system seems to hold some kind of implicit wake lock that prevents it from going to sleep and disconnecting your peripheral. This is automatic and doesn't require any permissions or programmatic intervention.

If you're *not* connected to a device, the operating system will treat your app like any other. If you need your app to stay awake in order to scan then you may need to manage your own wake lock. See http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleManager.html#pushWakeLock() and http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleManager.html#popWakeLock() for helper methods that can aid you here.

### What is SweetBlue's threading model?
Doing multi-threading in Java can be a huge source of bugs, so we made a deliberate decision to force the API such that it can only be called from the main thread (similar to Android's View library), and operation results are posted back to the main thread through asynchronous callbacks only. The model should be very familiar if you have any experience with JavaScript, for example. Under the hood of course SweetBlue does some multi-threading, but this is all hidden from you.

### How is reconnection handled?
In order to understand some of the decisions behind reconnect logic, one must first understand that disconnects can happen *very* frequently on Android even under the best of conditions. You may sometimes gets disconnects every few seconds even though you can trivially reconnect immediately afterwards.

So, when a disconnect occurs a BleDevice enters a state called RECONNECTING_SHORT_TERM. See docs here:

http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleDeviceState.html#RECONNECTING_SHORT_TERM

What this means is that SweetBlue temporarily hides the fact that the device actually disconnected while it tries to silently reconnect for several seconds. If this silent reconnection fails, a BleDevice notifies your app code of the disconnect and enters a state called:

http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleDeviceState.html#RECONNECTING_LONG_TERM

This means the device will automatically try connecting again and again until, e.g. it comes back into range. Overall by default SweetBlue is pretty aggressive about reconnecting due to how often random disconnects can occur even under the best of conditions. The short term reconnect is meant to hide the annoying transient disconnects from you, while the long term is a convenience to re-establish connection after legitimate disconnects (e.g. from out of range) as soon as possible.

You can control the reconnect behavior through the following if the defaults don’t work for your situation:

http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleDeviceConfig.html#reconnectPersistFilter_longTerm
http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleDeviceConfig.html#reconnectRequestFilter_longTerm
http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleDeviceConfig.html#reconnectPersistFilter_shortTerm
http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleDeviceConfig.html#reconnectRequestFilter_shortTerm

### If I have a known MAC address can I avoid scanning and just connect directly?
Yes, see http://idevicesinc.com/sweetblue/docs/api/com/idevicesinc/sweetblue/BleManager.html#newDevice(java.lang.String).

### What's the maximum amount of data you can write to a characteristic at a time?
Generally 20 bytes. This is a limitation imposed by the BLE specification. However, SweetBlue also has support for BLE's reliable write mechanism, which essentially breaks up writes greater than 20 bytes into individual packets where they're reassembled on the peripheral side and treated as one atomic chunk. In practice this is of limited use though because (a) it requires the firmware to implement such, and (b) doesn't usually work anyway. It's there to try though!