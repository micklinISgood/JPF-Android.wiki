# App Demo Video
[![demo](https://img.youtube.com/vi/-8uCbLmeoP4/0.jpg)](https://www.youtube.com/watch?v=-8uCbLmeoP4)

## NullPointerException 
#### Revert to [git commit id dd5d277](https://github.com/micklinISgood/linkus/commit/dd5d277e7de4dfc826002105c5e965aaf40338e6)
```java
git checkout dd5d277
```
```java
12-17 11:54:59.454  2901  2901 E AndroidRuntime: FATAL EXCEPTION: main
12-17 11:54:59.454  2901  2901 E AndroidRuntime: Process: com.example.linkusv1, PID: 2901
12-17 11:54:59.454  2901  2901 E AndroidRuntime: java.lang.RuntimeException: Unable to start activity ComponentInfo{com.example.linkusv1/com.example.linkusv1.marker}: java.lang.NullPointerException: Attempt to invoke interface method 'java.lang.String android.content.SharedPreferences.getString(java.lang.String, java.lang.String)' on a null object reference
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2665)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2726)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.ActivityThread.-wrap12(ActivityThread.java)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1477)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:102)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:154)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:6119)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:886)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:776)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: Caused by: java.lang.NullPointerException: Attempt to invoke interface method 'java.lang.String android.content.SharedPreferences.getString(java.lang.String, java.lang.String)' on a null object reference
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at com.example.linkusv1.marker.onCreate(marker.java:72)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.Activity.performCreate(Activity.java:6679)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1118)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2618)
12-17 11:54:59.454  2901  2901 E AndroidRuntime: 	... 9 more
12-17 11:54:59.454  1513  1555 W ActivityManager:   Force finishing activity com.example.linkusv1/.marker
```