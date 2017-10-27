The following minimum requirements are needed to utilize the Android Device Collector:
 
*    Min SDK API Level - 8
*    Application with the following permissions in the Android Manifest File:  
`<manifest ...>`  
  `. . .`  
 `<uses-permission android:name="android.permission.INTERNET" />`  
 `<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`  
  `. . .`  
`</manifest>`

The <uses-permission> elements must be children of the <manifest> element.
NOTE: A minimum requirement is what is required to run the software successfully.
 
*    To collect Geo Location and Device ID information (which is on by default), request the following permissions in the manifest: