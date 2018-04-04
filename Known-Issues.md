## Samsung Galaxy S7 running Marshmallow ##

 The S7 has a new feature called "Nearby device scanning". If this is on, it uses BLE to scan for nearby devices. This uses BLE **even if bluetooth is turned off in settings**. It interferes with scan results in unpredictable ways when using the pre-lollipop scanning API (which is what SweetBlue currently uses by default, or if you use BleScanMode.AUTO). To get around the issue, either turn off the feature in the phone's device settings, or use BleScanMode.POST_LOLLIPOP for the S7.

## OnePlus OnePlus2 and Motorola Moto X Pure ##
 While these devices will allow you to set a larger MTU size, when you try to write a larger payload, it will result in a write time out. From testing, 50 is the largest size that will reliably work.

## Scan Results on Android 8.1 ##
 Android 8.1 brought about an undocumented "feature" for battery saving. If you have a scan running without their built-in ScanFilter class, you will not get any scan results if the screen is off (regardless if you have a foreground service running). SweetBlue has bypassed using the built-in ScanFilter class, as originally we found it to not work very well, and was very restrictive.

Bug report: [https://issuetracker.google.com/issues/70619940](https://issuetracker.google.com/issues/70619940) (Marked won't fix)

See this commit: [https://android.googlesource.com/platform/packages/apps/Bluetooth/+/319aeae6f4ebd13678b4f77375d1804978c4a1e1](https://android.googlesource.com/platform/packages/apps/Bluetooth/+/319aeae6f4ebd13678b4f77375d1804978c4a1e1)

We've created a feature request to allow for wildcards in the built-in ScanFilter class, to allow for more flexible scanning. [https://issuetracker.google.com/issues/77544858](https://issuetracker.google.com/issues/77544858)

For release 2.52.16, we have added a hack to get around this problem. However, it's possible the hack will stop working in future OS releases.
