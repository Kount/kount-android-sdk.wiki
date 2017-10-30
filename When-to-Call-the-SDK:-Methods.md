When you invoke the SDK is entirely dependent on how your application works. We can make some suggestions that align with our Web site implementations. Our example implementation is extremely simple and does not cover real world uses. It exists to show what to call and in what order. Actual execution points are application dependent and should not be taken directly from the example.
 
The DeviceCollector does most of it’s work in the background. When it completes, has an error, or times out, it will notify the class passed in that implements the DeviceCollector.StatusListener. Protections have been put in place to make the library monitors itself and will quietly finish if it takes too long. In addition the usage of the DeviceCollector is not mandatory prior to the RIS call, so it can be turned off in the event that System API changes cause the DeviceCollector not to function properly. However, disabling the DeviceCollector will effectively turn off device fingerprinting for the payment transaction that is being assessed by RIS.
 
Here are some key points to consider when implementation of the library and how we would see it being used in most cases.
 
The process flows between libraries and servers is as follows:
![Android Mobile SDK Diagram](https://github.com/Kount/Kount.github.io/blob/master/img/android_mobilesdk_diagram_v2.png)