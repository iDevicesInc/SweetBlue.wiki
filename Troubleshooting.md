Developing a BLE application on Android can be frustrating even under the best of conditions. SweetBlue does as much as it can to make your life easier, but sometimes further troubleshooting steps must be taken to establish a reliable connection. The following advice is useful for both you as a developer and for your customer service team working with an end-user. Some of these are "make sure it's plugged in"-type of steps, but they bear listing for when you've tried absolutely everything else. In rough order of effectiveness...
 * Restarting the phone is usually the quickest and most effective option and has to be done occasionally even under the best of conditions.
 * Restarting the peripheral hardware can also a good step to perform regularly (depending on how good your embedded team is). Factory reset and take out batteries for a second or two to be sure.
 * `BleManager` has a `dropTacticalNuke()` method that can help alleviate certain issues. You may want to attach this method to a button in your app in a "Settings" or "Help" screen.
 * Make sure you're using the latest version of SweetBlue. New Android phones are always coming out and we're always finding new quirks that SweetBlue can cleanly work around under the hood. For end-users, make sure they're on the latest version of your app.
 * Make sure the device you're trying to connect to is actually advertising. Often this means some kind of blinking light on the hardware.
 * Stop all other bluetooth apps on the phone. The radio can get overloaded pretty easily.
 * Make sure the batteries in your peripheral are fresh.
 * Make sure phone and device are physically close together.
 * Try to connect in low interference areas, for example go outside away from lots of metal and other electronic devices.
 * Make sure device isn’t connected to another phone already. By default SweetBlue is aggressive about staying connected and reconnecting so you have to make sure other apps on other phones aren't stealing your thunder.
 * Mostly for end-users, make sure they're on the latest firmware version.
 * You can try reinstalling the app as a last resort but I can’t think of any issue this would solve (besides perhaps customer thinking they are on the latest version of app when they’re not).
 * If all else fails, try to connect to your peripheral using another phone or tablet. Even try on an iOS device. (LightBlue)[https://itunes.apple.com/us/app/lightblue-bluetooth-low-energy/id557428110?mt=8] is a good utility app. This just helps pares down the possibilities of what could be wrong.