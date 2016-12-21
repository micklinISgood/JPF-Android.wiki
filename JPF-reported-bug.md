```java
[INFO] not a valid source root: /home/jiayu/projects/jpf-android/jpf-android/src/examples
[INFO] watching for autoload annotation @gov.nasa.jpf.Const
[INFO] watching for autoload annotation @gov.nasa.jpf.NonNull
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-android/build/examples
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar
[INFO] collected system classpath: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/bin/classes:/home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/libs:/home/jiayu/projects/jpf-android/jpf-android/build/jpf-android-classes.jar:/home/jiayu/projects/jpf-android/jpf-android/lib/android.jar:/home/jiayu/projects/jpf-android/jpf-nhandler/build/examples:/home/jiayu/projects/jpf-android/jpf-core/build/jpf-classes.jar:/home/jiayu/projects/jpf-android/jpf-core/build/examples:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/resources.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/rt.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jsse.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jce.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/charsets.jar
[INFO] BFS Search
[INFO] VMListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] main() method injected into class: com.example.linkusv1.MainActivity
JavaPathfinder v7.0 (rev ${version}) - (C) RIACS/NASA Ames Research Center


====================================================== system under test
com.example.linkusv1.MainActivity.main()

====================================================== search started: 12/15/16 9:32 PM
[INFO] ServiceManager: Starting up the Android ServiceManager...0
Project path: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus
Detected ANT Project
[INFO] AndroidManifestParser: Manifest parsed successfully
[INFO] PackageManager: Ready!
[INFO] Context: Creating new Context.
[INFO] ActivityManager: Ready!
[INFO] WindowManager: Ready!
[INFO] ConnectivityManager: Ready!
[INFO] Context: sendStickyBroadcast(intent=Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) } ordered=false sticky=true permission=null
[INFO] BatteryService: Ready!
[INFO] ActivityThread: Starting up...
[INFO] Looper: Preparing Looper
[INFO] ScriptEnvironment: Ready!
[INFO] SearchListener added: gov.nasa.jpf.util.StateExtensionListener@5afd479c
[INFO] ScriptEnvironment: Running script /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/src/TestLinkus.es
[WARNING] ChecklistManager: Checklist verification not active.
[WARNING] Handler: The following Handler class should be static or leaks might occur: android.app.ActivityThread.H
[INFO] ActivityThread: Ready!
[INFO] Looper: Starting Looper
[INFO] MessageQueue: *************** MSG #: 0 eventID:0 pathID:01
[INFO] ActivityThread: Processing message BIND_APPLICATION
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] JPF_MessageQueue: *************** MSG #:1 eventID:1 pathID:0 action:@startIntent.setComponent("com.example.linkusv1.MainActivity")
[INFO] JPF_MessageQueue: Processing action "setComponent" on "@startIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:2 eventID:2 pathID:0 action:startActivity("@startIntent")
[INFO] JPF_MessageQueue: Processing action "startActivity" on "null" on Window "default"
[INFO] ActivityManager: Scheduling launch of Activity "com.example.linkusv1.MainActivity"
[INFO] MessageQueue: *************** MSG #: 3 eventID:2 pathID:01
[INFO] ActivityThread: Processing message LAUNCH_ACTIVITY
TESTINGnull
[INFO] Activity: Constucting Activity com.example.linkusv1.MainActivity
[INFO] ActivityThread: Performing launch of ActivityRecord{no component name}
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] Activity: com.example.linkusv1.MainActivity.attach()
[INFO] Window: Creating new Window for com.example.linkusv1.MainActivity
[INFO] Window: Creating new LayouInflator
[INFO] Context: getSystemService(name=layout_inflater)
[INFO] Activity: com.example.linkusv1.MainActivity.onCreate()
[INFO] Loaded layout file /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/res/layout/activity_main.xml
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1711957716
[WARNING] LayoutInflator could not find ViewID for: linearlayout_767224527

====================================================== error 1
gov.nasa.jpf.vm.NoUncaughtExceptionsProperty
java.lang.UnsatisfiedLinkError: cannot find native android.graphics.Matrix.native_create
	at android.graphics.Matrix.native_create(no peer)
	at android.graphics.Matrix.<init>(Matrix.java:231)
	at android.graphics.Matrix$1.<init>(Matrix.java:41)
	at android.graphics.Matrix.<clinit>(Matrix.java:41)
	at android.widget.ImageView.initImageView(ImageView.java:164)
	at android.widget.ImageView.<init>(ImageView.java:105)
	at java.lang.reflect.Constructor.newInstance(gov.nasa.jpf.vm.JPF_java_lang_reflect_Constructor)
	at android.view.LayoutInflater.inflateView(LayoutInflater.java:174)
	at android.view.LayoutInflater.visit(LayoutInflater.java:106)
	at android.view.LayoutInflater.visit(LayoutInflater.java:114)
	at android.view.LayoutInflater.visit(LayoutInflater.java:114)
	at android.view.LayoutInflater.inflate(LayoutInflater.java:75)
	at android.view.Window.setContentView(Window.java:103)
	at android.app.Activity.setContentView(Activity.java:703)
	at com.example.linkusv1.MainActivity.onCreate(MainActivity.java:71)
	at android.app.Activity.performCreate(Activity.java:1838)
	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:361)
	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:1188)
	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:1245)
	at android.app.ActivityThread.access$400(ActivityThread.java:97)
	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:642)
	at android.os.Handler.dispatchMessage(Handler.java:53)
	at android.os.Looper.loop(Looper.java:103)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.linkusv1.MainActivity.main(MainActivity.java:0)

====================================================== error input sequence

@startIntent.setComponent("com.example.linkusv1.MainActivity")
startActivity("@startIntent")

====================================================== coverage statistics

-------------------------------------------- class coverage ------------------------------------------------
bytecode            line                basic-block         branch              methods             location
------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------------------------
 -                   -                   -                   -                   -                   -                 total

====================================================== results
error #1: gov.nasa.jpf.vm.NoUncaughtExceptionsProperty "java.lang.UnsatisfiedLinkError: cannot find native..."

====================================================== statistics
elapsed time:       00:00:00
states:             new=1,visited=0,backtracked=0,end=0
search:             maxDepth=1,constraints=0
choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0
heap:               new=2862,released=0,maxLive=0,gcCycles=0
instructions:       26882
max memory:         114MB
loaded code:        classes=189,methods=3945

====================================================== search finished: 12/15/16 9:32 PM
```

## null string path
```java
[INFO] not a valid source root: /home/jiayu/projects/jpf-android/jpf-android/src/examples
[INFO] watching for autoload annotation @gov.nasa.jpf.Const
[INFO] watching for autoload annotation @gov.nasa.jpf.NonNull
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-android/build/examples
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar
[INFO] collected system classpath: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/bin/classes:/home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/libs:/home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/libs/EvalEx-1.0.jar:/home/jiayu/projects/jpf-android/jpf-android/build/jpf-android-classes.jar:/home/jiayu/projects/jpf-android/jpf-android/lib/android.jar:/home/jiayu/projects/jpf-android/jpf-nhandler/build/examples:/home/jiayu/projects/jpf-android/jpf-core/build/jpf-classes.jar:/home/jiayu/projects/jpf-android/jpf-core/build/examples:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/resources.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/rt.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jsse.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jce.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/charsets.jar
[INFO] BFS Search
[INFO] VMListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] main() method injected into class: com.example.linkusv1.MainActivity
JavaPathfinder v7.0 (rev ${version}) - (C) RIACS/NASA Ames Research Center


====================================================== system under test
com.example.linkusv1.MainActivity.main()

====================================================== search started: 12/20/16 7:25 PM
[INFO] ServiceManager: Starting up the Android ServiceManager...0
Project path: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus
Detected ANT Project
[INFO] AndroidManifestParser: Manifest parsed successfully
[INFO] PackageManager: Ready!
[INFO] Context: Creating new Context.
[INFO] ActivityManager: Ready!
[INFO] WindowManager: Ready!
[INFO] ConnectivityManager: Ready!
[INFO] Context: sendStickyBroadcast(intent=Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) } ordered=false sticky=true permission=null
[INFO] BatteryService: Ready!
[INFO] ActivityThread: Starting up...
[INFO] Looper: Preparing Looper
[INFO] ScriptEnvironment: Ready!
[INFO] SearchListener added: gov.nasa.jpf.util.StateExtensionListener@4e885ea3
[INFO] ScriptEnvironment: Running script /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/src/TestLinkus.es
[WARNING] ChecklistManager: Checklist verification not active.
[WARNING] Handler: The following Handler class should be static or leaks might occur: android.app.ActivityThread.H
[INFO] ActivityThread: Ready!
[INFO] Looper: Starting Looper
[INFO] MessageQueue: *************** MSG #: 0 eventID:0 pathID:01
[INFO] ActivityThread: Processing message BIND_APPLICATION
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] JPF_MessageQueue: *************** MSG #:1 eventID:1 pathID:0 action:@startIntent.setComponent("com.example.linkusv1.MainActivity")
[INFO] JPF_MessageQueue: Processing action "setComponent" on "@startIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:2 eventID:2 pathID:0 action:startActivity("@startIntent")
[INFO] JPF_MessageQueue: Processing action "startActivity" on "null" on Window "default"
[INFO] ActivityManager: Scheduling launch of Activity "com.example.linkusv1.MainActivity"
[INFO] MessageQueue: *************** MSG #: 3 eventID:2 pathID:01
[INFO] ActivityThread: Processing message LAUNCH_ACTIVITY
TESTINGnull
[INFO] Activity: Constucting Activity com.example.linkusv1.MainActivity
[INFO] ActivityThread: Performing launch of ActivityRecord{no component name}
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] Activity: com.example.linkusv1.MainActivity.attach()
[INFO] Window: Creating new Window for com.example.linkusv1.MainActivity
[INFO] Window: Creating new LayouInflator
[INFO] Context: getSystemService(name=layout_inflater)
[INFO] Activity: com.example.linkusv1.MainActivity.onCreate()
[INFO] Loaded layout file /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/res/layout/activity_main.xml
[WARNING] LayoutInflator could not find ViewID for: linearlayout_484873262
[WARNING] LayoutInflator could not find ViewID for: linearlayout_887430306
java.lang.RuntimeException: Unable to start activity ComponentInfo{com.example.linkusv1/com.example.linkusv1.MainActivity}: java.lang.NullPointerException: Calling 'getPath()Ljava/lang/String;' on null object
	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:1222)
	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:1245)
	at android.app.ActivityThread.access$400(ActivityThread.java:97)
	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:642)
	at android.os.Handler.dispatchMessage(Handler.java:53)
	at android.os.Looper.loop(Looper.java:103)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.linkusv1.MainActivity.main(MainActivity.java:0)
Caused by: java.lang.NullPointerException: Calling 'getPath()Ljava/lang/String;' on null object
	at android.app.SharedPreferencesImpl.makeBackupFile(SharedPreferencesImpl.java:135)
	at android.app.SharedPreferencesImpl.<init>(SharedPreferencesImpl.java:73)
	at android.app.ContextImpl.getSharedPreferences(ContextImpl.java:307)
	at android.content.ContextWrapper.getSharedPreferences(ContextWrapper.java:153)
	at android.preference.PreferenceManager.getDefaultSharedPreferences(PreferenceManager.java:366)
	at com.example.linkusv1.MainActivity.onCreate(MainActivity.java:73)
	at android.app.Activity.performCreate(Activity.java:1838)
	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:361)
	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:1188)
	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:1245)
	at android.app.ActivityThread.access$400(ActivityThread.java:97)
	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:642)
	at android.os.Handler.dispatchMessage(Handler.java:53)
	at android.os.Looper.loop(Looper.java:103)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.linkusv1.MainActivity.main(MainActivity.java:0)

====================================================== coverage statistics

-------------------------------------------- class coverage ------------------------------------------------
bytecode            line                basic-block         branch              methods             location
------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------------------------
 -                   -                   -                   -                   -                   -                 total

====================================================== results
no errors detected

====================================================== statistics
elapsed time:       00:00:01
states:             new=1,visited=0,backtracked=1,end=1
search:             maxDepth=1,constraints=0
choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0
heap:               new=2856,released=436,maxLive=0,gcCycles=1
instructions:       26893
max memory:         90MB
loaded code:        classes=190,methods=3899

====================================================== search finished: 12/20/16 7:25 PM

```
## packet not found
```java
[INFO] not a valid source root: /home/jiayu/projects/jpf-android/jpf-android/src/examples
[INFO] watching for autoload annotation @gov.nasa.jpf.Const
[INFO] watching for autoload annotation @gov.nasa.jpf.NonNull
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-android/build/examples
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar
[INFO] collected system classpath: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/bin/classes:/home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/libs:/home/jiayu/projects/jpf-android/jpf-android/build/jpf-android-classes.jar:/home/jiayu/projects/jpf-android/jpf-android/lib/android.jar:/home/jiayu/projects/jpf-android/jpf-nhandler/build/examples:/home/jiayu/projects/jpf-android/jpf-core/build/jpf-classes.jar:/home/jiayu/projects/jpf-android/jpf-core/build/examples:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/resources.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/rt.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jsse.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jce.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/charsets.jar
[INFO] BFS Search
[INFO] VMListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] main() method injected into class: com.example.linkusv1.MainActivity
JavaPathfinder v7.0 (rev ${version}) - (C) RIACS/NASA Ames Research Center


====================================================== system under test
com.example.linkusv1.MainActivity.main()

====================================================== search started: 12/15/16 9:32 PM
[INFO] ServiceManager: Starting up the Android ServiceManager...0
Project path: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus
Detected ANT Project
[INFO] AndroidManifestParser: Manifest parsed successfully
[INFO] PackageManager: Ready!
[INFO] Context: Creating new Context.
[INFO] ActivityManager: Ready!
[INFO] WindowManager: Ready!
[INFO] ConnectivityManager: Ready!
[INFO] Context: sendStickyBroadcast(intent=Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) } ordered=false sticky=true permission=null
[INFO] BatteryService: Ready!
[INFO] ActivityThread: Starting up...
[INFO] Looper: Preparing Looper
[INFO] ScriptEnvironment: Ready!
[INFO] SearchListener added: gov.nasa.jpf.util.StateExtensionListener@5afd479c
[INFO] ScriptEnvironment: Running script /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/src/TestLinkus.es
[WARNING] ChecklistManager: Checklist verification not active.
[WARNING] Handler: The following Handler class should be static or leaks might occur: android.app.ActivityThread.H
[INFO] ActivityThread: Ready!
[INFO] Looper: Starting Looper
[INFO] MessageQueue: *************** MSG #: 0 eventID:0 pathID:01
[INFO] ActivityThread: Processing message BIND_APPLICATION
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] JPF_MessageQueue: *************** MSG #:1 eventID:1 pathID:0 action:@startIntent.setComponent("com.example.linkusv1.MainActivity")
[INFO] JPF_MessageQueue: Processing action "setComponent" on "@startIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:2 eventID:2 pathID:0 action:startActivity("@startIntent")
[INFO] JPF_MessageQueue: Processing action "startActivity" on "null" on Window "default"
[INFO] ActivityManager: Scheduling launch of Activity "com.example.linkusv1.MainActivity"
[INFO] MessageQueue: *************** MSG #: 3 eventID:2 pathID:01
[INFO] ActivityThread: Processing message LAUNCH_ACTIVITY
TESTINGnull
[INFO] Activity: Constucting Activity com.example.linkusv1.MainActivity
[INFO] ActivityThread: Performing launch of ActivityRecord{no component name}
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] Activity: com.example.linkusv1.MainActivity.attach()
[INFO] Window: Creating new Window for com.example.linkusv1.MainActivity
[INFO] Window: Creating new LayouInflator
[INFO] Context: getSystemService(name=layout_inflater)
[INFO] Activity: com.example.linkusv1.MainActivity.onCreate()
[INFO] Loaded layout file /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/res/layout/activity_main.xml
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1711957716
[WARNING] LayoutInflator could not find ViewID for: linearlayout_767224527

====================================================== error 1
gov.nasa.jpf.vm.NoUncaughtExceptionsProperty
java.lang.UnsatisfiedLinkError: cannot find native android.graphics.Matrix.native_create
	at android.graphics.Matrix.native_create(no peer)
	at android.graphics.Matrix.<init>(Matrix.java:231)
	at android.graphics.Matrix$1.<init>(Matrix.java:41)
	at android.graphics.Matrix.<clinit>(Matrix.java:41)
	at android.widget.ImageView.initImageView(ImageView.java:164)
	at android.widget.ImageView.<init>(ImageView.java:105)
	at java.lang.reflect.Constructor.newInstance(gov.nasa.jpf.vm.JPF_java_lang_reflect_Constructor)
	at android.view.LayoutInflater.inflateView(LayoutInflater.java:174)
	at android.view.LayoutInflater.visit(LayoutInflater.java:106)
	at android.view.LayoutInflater.visit(LayoutInflater.java:114)
	at android.view.LayoutInflater.visit(LayoutInflater.java:114)
	at android.view.LayoutInflater.inflate(LayoutInflater.java:75)
	at android.view.Window.setContentView(Window.java:103)
	at android.app.Activity.setContentView(Activity.java:703)
	at com.example.linkusv1.MainActivity.onCreate(MainActivity.java:71)
	at android.app.Activity.performCreate(Activity.java:1838)
	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:361)
	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:1188)
	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:1245)
	at android.app.ActivityThread.access$400(ActivityThread.java:97)
	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:642)
	at android.os.Handler.dispatchMessage(Handler.java:53)
	at android.os.Looper.loop(Looper.java:103)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.linkusv1.MainActivity.main(MainActivity.java:0)

====================================================== error input sequence

@startIntent.setComponent("com.example.linkusv1.MainActivity")
startActivity("@startIntent")

====================================================== coverage statistics

-------------------------------------------- class coverage ------------------------------------------------
bytecode            line                basic-block         branch              methods             location
------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------------------------
 -                   -                   -                   -                   -                   -                 total

====================================================== results
error #1: gov.nasa.jpf.vm.NoUncaughtExceptionsProperty "java.lang.UnsatisfiedLinkError: cannot find native..."

====================================================== statistics
elapsed time:       00:00:00
states:             new=1,visited=0,backtracked=0,end=0
search:             maxDepth=1,constraints=0
choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0
heap:               new=2862,released=0,maxLive=0,gcCycles=0
instructions:       26882
max memory:         114MB
loaded code:        classes=189,methods=3945

====================================================== search finished: 12/15/16 9:32 PM
[INFO] not a valid source root: /home/jiayu/projects/jpf-android/jpf-android/src/examples
[INFO] watching for autoload annotation @gov.nasa.jpf.Const
[INFO] watching for autoload annotation @gov.nasa.jpf.NonNull
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-android/build/examples
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar
[INFO] collected system classpath: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/build/classes/release:/home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/libs:/home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/libs/EvalEx-1.0.jar:/home/jiayu/projects/jpf-android/jpf-android/build/jpf-android-classes.jar:/home/jiayu/projects/jpf-android/jpf-android/lib/android.jar:/home/jiayu/projects/jpf-android/jpf-nhandler/build/examples:/home/jiayu/projects/jpf-android/jpf-core/build/jpf-classes.jar:/home/jiayu/projects/jpf-android/jpf-core/build/examples:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/resources.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/rt.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jsse.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jce.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/charsets.jar
[INFO] BFS Search
[INFO] VMListener added: gov.nasa.jpf.report.Statistics@5a0fcf50
[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@5a0fcf50
[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@54fba1ac
[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@54fba1ac
[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@54334eca
[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@54334eca
[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@7479daf5
[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@7479daf5
[INFO] main() method injected into class: com.example.linkusv1.MainActivity
JavaPathfinder v7.0 (rev ${version}) - (C) RIACS/NASA Ames Research Center


====================================================== system under test
com.example.linkusv1.MainActivity.main()

====================================================== search started: 12/20/16 9:14 PM
[INFO] ServiceManager: Starting up the Android ServiceManager...0
Project path: /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus
Detected ANT Project
[INFO] AndroidManifestParser: Manifest parsed successfully
[INFO] PackageManager: Ready!
[INFO] Context: Creating new Context.
[INFO] ActivityManager: Ready!
[INFO] WindowManager: Ready!
[INFO] ConnectivityManager: Ready!
[INFO] Context: sendStickyBroadcast(intent=Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) } ordered=false sticky=true permission=null
[INFO] BatteryService: Ready!
[INFO] ActivityThread: Starting up...
[INFO] Looper: Preparing Looper
[INFO] ScriptEnvironment: Ready!
[INFO] SearchListener added: gov.nasa.jpf.util.StateExtensionListener@5afd479c
[INFO] ScriptEnvironment: Running script /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/src/TestLinkus.es
[WARNING] ChecklistManager: Checklist verification not active.
[WARNING] Handler: The following Handler class should be static or leaks might occur: android.app.ActivityThread.H
[INFO] ActivityThread: Ready!
[INFO] Looper: Starting Looper
[INFO] MessageQueue: *************** MSG #: 0 eventID:0 pathID:01
[INFO] ActivityThread: Processing message BIND_APPLICATION
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] JPF_MessageQueue: *************** MSG #:1 eventID:1 pathID:0 action:@startIntent.setComponent("com.example.linkusv1.MainActivity")
[INFO] JPF_MessageQueue: Processing action "setComponent" on "@startIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:2 eventID:2 pathID:0 action:startActivity("@startIntent")
[INFO] JPF_MessageQueue: Processing action "startActivity" on "null" on Window "default"
[INFO] ActivityManager: Scheduling launch of Activity "com.example.linkusv1.MainActivity"
[INFO] MessageQueue: *************** MSG #: 3 eventID:2 pathID:01
[INFO] ActivityThread: Processing message LAUNCH_ACTIVITY
TESTINGnull
[INFO] Activity: Constucting Activity com.example.linkusv1.MainActivity
[INFO] ActivityThread: Performing launch of ActivityRecord{no component name}
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41728
[INFO] Activity: com.example.linkusv1.MainActivity.attach()
[INFO] Window: Creating new Window for com.example.linkusv1.MainActivity
[INFO] Window: Creating new LayouInflator
[INFO] Context: getSystemService(name=layout_inflater)
[INFO] Activity: com.example.linkusv1.MainActivity.onCreate()
[INFO] Loaded layout file /home/jiayu/projects/jpf-android/jpf-android/../Applications/linkus/res/layout/activity_main.xml
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1711957716
[WARNING] LayoutInflator could not find ViewID for: linearlayout_767224527
hahahahahha Crash!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
start==================================================================
java.lang.NullPointerException: Calling 'getPath()Ljava/lang/String;' on null object
	at android.app.SharedPreferencesImpl.makeBackupFile(SharedPreferencesImpl.java:135)
	at android.app.SharedPreferencesImpl.<init>(SharedPreferencesImpl.java:73)
	at android.app.ContextImpl.getSharedPreferences(ContextImpl.java:307)
	at android.content.ContextWrapper.getSharedPreferences(ContextWrapper.java:153)
	at android.preference.PreferenceManager.getDefaultSharedPreferences(PreferenceManager.java:366)
	at com.example.linkusv1.MainActivity.onCreate(MainActivity.java:74)
	at android.app.Activity.performCreate(Activity.java:1838)
	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:361)
	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:1188)
	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:1245)
	at android.app.ActivityThread.access$400(ActivityThread.java:97)
	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:642)
	at android.os.Handler.dispatchMessage(Handler.java:53)
	at android.os.Looper.loop(Looper.java:103)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.linkusv1.MainActivity.main(MainActivity.java:0)
end==================================================================
[INFO] Context: registerReceiver(receiver=com.example.linkusv1.MainActivity$1@41636 filter=android.content.IntentFilter@41154 permission=null)
[INFO] ActivityManager: Registering BroadcastReceiver [ name=com.example.linkusv1.MainActivity$1 ] with IntentFilter [ action=upload]
[INFO] ActivityManager: Returning null for registered receiver BroadcastReceiver [ name=com.example.linkusv1.MainActivity$1 ]
java.lang.RuntimeException: Unable to start activity ComponentInfo{com.example.linkusv1/com.example.linkusv1.MainActivity}: java.lang.ClassNotFoundException: class not found: org.json.JSONObject
	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:1222)
	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:1245)
	at android.app.ActivityThread.access$400(ActivityThread.java:97)
	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:642)
	at android.os.Handler.dispatchMessage(Handler.java:53)
	at android.os.Looper.loop(Looper.java:103)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.linkusv1.MainActivity.main(MainActivity.java:0)
Caused by: java.lang.ClassNotFoundException: class not found: org.json.JSONObject
	at com.example.linkusv1.MainActivity.onCreate(MainActivity.java:103)
	at android.app.Activity.performCreate(Activity.java:1838)
	at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:361)
	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:1188)
	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:1245)
	at android.app.ActivityThread.access$400(ActivityThread.java:97)
	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:642)
	at android.os.Handler.dispatchMessage(Handler.java:53)
	at android.os.Looper.loop(Looper.java:103)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.linkusv1.MainActivity.main(MainActivity.java:0)

====================================================== coverage statistics

-------------------------------------------- class coverage ------------------------------------------------
bytecode            line                basic-block         branch              methods             location
------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------------------------
 -                   -                   -                   -                   -                   -                 total

====================================================== results
no errors detected

====================================================== statistics
elapsed time:       00:00:01
states:             new=1,visited=0,backtracked=1,end=1
search:             maxDepth=1,constraints=0
choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0
heap:               new=2988,released=484,maxLive=0,gcCycles=1
instructions:       29170
max memory:         114MB
loaded code:        classes=201,methods=3945

====================================================== search finished: 12/20/16 9:14 PM
```