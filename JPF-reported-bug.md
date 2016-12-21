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
##RSSReader
```java
[INFO] not a valid source root: /home/jiayu/projects/jpf-android/jpf-android/src/examples
[INFO] watching for autoload annotation @gov.nasa.jpf.Const
[INFO] watching for autoload annotation @gov.nasa.jpf.NonNull
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-android/../Applications/RSSReader/bin/classes
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-android/build/examples
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar
[INFO] collected system classpath: /home/jiayu/projects/jpf-android/jpf-android/../Applications/RSSReader/build/classes/release:/home/jiayu/projects/jpf-android/jpf-android/build/jpf-android-classes.jar:/home/jiayu/projects/jpf-android/jpf-android/lib/android.jar:/home/jiayu/projects/jpf-android/jpf-nhandler/build/examples:/home/jiayu/projects/jpf-android/jpf-core/build/jpf-classes.jar:/home/jiayu/projects/jpf-android/jpf-core/build/examples:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/resources.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/rt.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jsse.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jce.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/charsets.jar
[INFO] VMListener added: gov.nasa.jpf.report.Statistics@d1dca40
[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@d1dca40
[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@39f7d5c3
[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@39f7d5c3
[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@3df312f0
[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@3df312f0
[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@21606a56
[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@21606a56
[INFO] main() method injected into class: za.android.vdm.rssreader.TimelineActivity
[INFO] added class candidate: za.android.vdm.rssreader.TimelineActivity
[INFO] used class: za.android.vdm.rssreader.TimelineActivity
[INFO] add method: <init>()V
[INFO] add method: onCreate(Landroid/os/Bundle;)V
[INFO] add method: onStart()V
[INFO] add method: onResume()V
[INFO] add method: onPause()V
[INFO] add method: onStop()V
[INFO] add method: stopUpdatingService()V
[INFO] add method: onDestroy()V
[INFO] add method: updateListView(Landroid/database/Cursor;)V
[INFO] add method: loadRSSItemsFromDB()Landroid/database/Cursor;
[INFO] add method: main([Ljava/lang/String;)V
JavaPathfinder v7.0 (rev ${version}) - (C) RIACS/NASA Ames Research Center


====================================================== system under test
za.android.vdm.rssreader.TimelineActivity.main()

====================================================== search started: 12/21/16 1:46 AM
[INFO] ServiceManager: Starting up the Android ServiceManager...0
Project path: /home/jiayu/projects/jpf-android/jpf-android/../Applications/RSSReader
Detected Gradle Project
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
[INFO] SearchListener added: gov.nasa.jpf.util.StateExtensionListener@16cbfbed
[INFO] ScriptEnvironment: Running script /home/jiayu/projects/jpf-android/Applications/RSSReader/src/TestRSS.es
[INFO] ChecklistManager: Checklist verification active.
[INFO] ChecklistManager: Ready!
[INFO] SearchListener added: gov.nasa.jpf.util.StateExtensionListener@90f2b4a
[INFO] VMListener added: gov.nasa.jpf.android.checkpoint.CheckpointListener@7d16894d
[INFO] SearchListener added: gov.nasa.jpf.android.checkpoint.CheckpointListener@7d16894d
[INFO] VMListener added: gov.nasa.jpf.android.checkpoint.ChecklistPublisher@52905e63
[INFO] SearchListener added: gov.nasa.jpf.android.checkpoint.ChecklistPublisher@52905e63
[INFO] VMListener added: gov.nasa.jpf.android.checkpoint.ThreadListener@424dfee
[INFO] SearchListener added: gov.nasa.jpf.android.checkpoint.ThreadListener@424dfee
[WARNING] Handler: The following Handler class should be static or leaks might occur: android.app.ActivityThread.H
[INFO] ActivityThread: Ready!
[INFO] Looper: Starting Looper
[INFO] MessageQueue: *************** MSG #: 0 eventID:0 pathID:01
[INFO] ActivityThread: Processing message BIND_APPLICATION
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41740
[INFO] added class candidate: za.android.vdm.rssreader.RSSReaderApplication
[INFO] used class: za.android.vdm.rssreader.RSSReaderApplication
[INFO] add method: <init>()V
[INFO] add method: onCreate()V
[INFO] add method: onTerminate()V
[INFO] add method: getDatabase()Lza/android/vdm/rssreader/provider/DatabaseInterface;
[INFO] add method: <clinit>()V
[INFO] RSSReaderApplication: onCreate()0
[INFO] added class candidate: za.android.vdm.rssreader.provider.DatabaseInterface
[INFO] used class: za.android.vdm.rssreader.provider.DatabaseInterface
[INFO] add method: <init>(Landroid/content/Context;)V
[INFO] add method: insertFeedItems(Landroid/content/ContentValues;)V
[INFO] add method: getRSSFeedUpdates()Landroid/database/Cursor;
[INFO] add method: getRSSFeeds()Landroid/database/Cursor;
[INFO] add method: updatefeed(ILjava/lang/String;Ljava/lang/String;J)V
[INFO] add method: clearData()V
[INFO] add method: close()V
[INFO] add method: access$000()Ljava/lang/String;
[INFO] add method: <clinit>()V
[INFO] DatabaseInterface: Initialising database
[INFO] added class candidate: za.android.vdm.rssreader.provider.DatabaseInterface$DatabaseManager
[INFO] used class: za.android.vdm.rssreader.provider.DatabaseInterface$DatabaseManager
[INFO] add method: <init>(Lza/android/vdm/rssreader/provider/DatabaseInterface;Landroid/content/Context;)V
[INFO] add method: onCreate(Landroid/database/sqlite/SQLiteDatabase;)V
[INFO] add method: onUpgrade(Landroid/database/sqlite/SQLiteDatabase;II)V
[INFO] SQLiteDatabase: Executing SQL CREATE TABLE rssfeed(_id  INTEGER PRIMARY KEY AUTOINCREMENT, title String, description text, link String, pub_date String,last_time_inserted long);
[INFO] SQLiteDatabase: Executing SQL CREATE TABLE rssitem(_id  INTEGER PRIMARY KEY AUTOINCREMENT, title String, description text, link String, pub_date long, feed_id int )
[INFO] SQLiteDatabase: Inserting value TechCrunch into rssfeed
[INFO] JPF_MessageQueue: *************** MSG #:1 eventID:1 pathID:0 action:@urlInputStreamIntent.putExtraString("url","http://feeds.feedburner.com/Mobilecrunch.rss")
[INFO] JPF_MessageQueue: Processing action "putExtraString" on "@urlInputStreamIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:2 eventID:2 pathID:0 action:@urlInputStreamIntent.putExtraString("file","src/input.rss")
[INFO] JPF_MessageQueue: Processing action "putExtraString" on "@urlInputStreamIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:3 eventID:3 pathID:0 action:sendBroadcast("@urlInputStreamIntent")
[INFO] JPF_MessageQueue: Processing action "sendBroadcast" on "null" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:4 pathID:0 action:@startIntent.setComponent("za.android.vdm.rssreader.TimelineActivity")
[INFO] JPF_MessageQueue: Processing action "setComponent" on "@startIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:5 pathID:0 action:startActivity("@startIntent")
[INFO] JPF_MessageQueue: Processing action "startActivity" on "null" on Window "default"
[INFO] ActivityManager: Scheduling launch of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 6 eventID:5 pathID:01
[INFO] ActivityThread: Processing message LAUNCH_ACTIVITY
TESTINGnull
[INFO] Activity: Constucting Activity za.android.vdm.rssreader.TimelineActivity
[INFO] ActivityThread: Performing launch of ActivityRecord{no component name}
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41740
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.attach()
[INFO] Window: Creating new Window for za.android.vdm.rssreader.TimelineActivity
[INFO] Window: Creating new LayouInflator
[INFO] Context: getSystemService(name=layout_inflater)
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onCreate()
[INFO] Loaded layout file /home/jiayu/projects/jpf-android/jpf-android/../Applications/RSSReader/build/res/all/release/layout/timeline.xml
[WARNING] LayoutInflator could not find ViewID for: linearlayout_591062278
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1509640694
[WARNING] LayoutInflator could not find ViewID for: textview_11854753
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStart()
[INFO] added class candidate: za.android.vdm.rssreader.TimelineActivity$1
[INFO] used class: za.android.vdm.rssreader.TimelineActivity$1
[INFO] add method: <init>(Lza/android/vdm/rssreader/TimelineActivity;)V
[INFO] add method: onClick(Landroid/view/View;)V
[INFO] added class candidate: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver
[INFO] used class: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver
[INFO] add method: <init>(Lza/android/vdm/rssreader/TimelineActivity;)V
[INFO] add method: onReceive(Landroid/content/Context;Landroid/content/Intent;)V
[INFO] TimelineActivity: Registered TimelineReceiver
[INFO] Context: registerReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103 filter=android.content.IntentFilter@41102 permission=com.vdm.blogger.SEND_TIMELINE_NOTIFICATIONS)
[INFO] ActivityManager: Registering BroadcastReceiver [ name=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver ] with IntentFilter [ action=com.vdm.blogger.NEW_STATUS]
[INFO] ActivityManager: Returning null for registered receiver BroadcastReceiver [ name=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver ]
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPostCreate()
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onResume()
[INFO] TimelineActivity: onResume
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPostResume()
[INFO] WindowManager: null ----> Window [name=za.android.vdm.rssreader.TimelineActivity, mTitleView=null, mTitle=null]
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:6 pathID:0 action:device.setWifi("OFF")
[INFO] JPF_MessageQueue: Processing action "setWifi" on "device" on Window "za.android.vdm.rssreader.TimelineActivity"
Got state disconnected: true
[INFO] Context: sendBroadcast(intent=Intent { act=android.net.conn.CONNECTIVITY_CHANGE })
[INFO] ActivityManager: Broadcast Intent { act=android.net.conn.CONNECTIVITY_CHANGE } ordered=false sticky=false permission=null
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [ResolveInfo{a788 za.android.vdm.rssreader.receivers.NetworkReceiver p=0 o=0 m=0x0}] []
[INFO] ActivityManager: Enqueue broadcast: android.net.conn.CONNECTIVITY_CHANGE replacePending=false
[INFO] ActivityManager: Enqueueing ordered broadcast BroadcastRecord{a757 android.net.conn.CONNECTIVITY_CHANGE}: prev had 0
[INFO] ActivityManager: Broadcast android.net.conn.CONNECTIVITY_CHANGE seq=-1 enqueued.
[INFO] ActivityManager: Processesing Next Broadcast 0 broadcasts, 1 ordered broadcasts
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] ActivityManager: Get next Ordered Broadcast BroadcastRecord{a757 android.net.conn.CONNECTIVITY_CHANGE}
[INFO] ActivityManager: Get Broadcast  receivers[ResolveInfo{a788 za.android.vdm.rssreader.receivers.NetworkReceiver p=0 o=0 m=0x0}]
[INFO] ActivityManager: Get Broadcast next receiver: 0 num receivers:1
[INFO] ActivityManager: Process cur broadcast BroadcastRecord{a757 android.net.conn.CONNECTIVITY_CHANGE}
[INFO] ActivityManager: Delivering to component ComponentInfo{za.android.vdm.rssreader/za.android.vdm.rssreader.receivers.NetworkReceiver}: BroadcastRecord{a757 android.net.conn.CONNECTIVITY_CHANGE}
[INFO] ActivityManager: Process cur broadcast BroadcastRecord{a757 android.net.conn.CONNECTIVITY_CHANGE} DELIVERED to app 
[INFO] MessageQueue: *************** MSG #: 8 eventID:6 pathID:01
[INFO] ActivityThread: Processing message RECEIVER
[INFO] added class candidate: za.android.vdm.rssreader.receivers.NetworkReceiver
[INFO] used class: za.android.vdm.rssreader.receivers.NetworkReceiver
[INFO] add method: <init>()V
[INFO] add method: onReceive(Landroid/content/Context;Landroid/content/Intent;)V
[INFO] BroadcastReceiver: za.android.vdm.rssreader.receivers.NetworkReceiver.onReceive with Intent { act=android.net.conn.CONNECTIVITY_CHANGE cmp=za.android.vdm.rssreader/.receivers.NetworkReceiver }
[INFO] CheckPointListener: Checkpoint reached "networkStatusChange" for path(e_ID:6 p_id:01 threadname main)
[INFO] Context: getSystemService(name=connectivity)
[INFO] ActivityManager: Processesing Next Broadcast 0 broadcasts, 1 ordered broadcasts
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] ActivityManager: Get next Ordered Broadcast BroadcastRecord{a757 android.net.conn.CONNECTIVITY_CHANGE}
[INFO] ActivityManager: Get Broadcast  receivers[ResolveInfo{a788 za.android.vdm.rssreader.receivers.NetworkReceiver p=0 o=0 m=0x0}]
[INFO] ActivityManager: Get Broadcast next receiver: 1 num receivers:1
[INFO] ActivityManager: Finished with ordered broadcast BroadcastRecord{a757 android.net.conn.CONNECTIVITY_CHANGE}
[INFO] JPF_MessageQueue: *************** MSG #:9 eventID:7 pathID:0 action:device.setBattery("100%")
[INFO] JPF_MessageQueue: Processing action "setBattery" on "device" on Window "za.android.vdm.rssreader.TimelineActivity"
Got Battery state:100
[INFO] Context: sendStickyBroadcast(intent=Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) } ordered=false sticky=true permission=null
[INFO] Context: sendBroadcast(intent=Intent { act=android.intent.action.ACTION_POWER_DISCONNECTED flg=0x10000000 })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.ACTION_POWER_DISCONNECTED flg=0x10000000 } ordered=false sticky=false permission=null
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] []
[INFO] ActivityManager: Enqueue broadcast: android.intent.action.ACTION_POWER_DISCONNECTED replacePending=false
[INFO] ActivityManager: Processesing Next Broadcast 0 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] JPF_MessageQueue: *************** MSG #:10 eventID:8 pathID:0 action:$buttonRefresh.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonRefresh" on Window "za.android.vdm.rssreader.TimelineActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonRefresh onClick null]
[INFO] Window: Dispatching $buttonRefresh.onClick
[INFO] Window: Trying::: buttonRefresh.null
[INFO] CheckPointListener: Checkpoint reached "update" for path(e_ID:8 p_id:0 threadname main)
[INFO] added class candidate: za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] used class: za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] add method: <init>()V
[INFO] add method: onCreate()V
[INFO] add method: onStartCommand(Landroid/content/Intent;II)I
[INFO] add method: runUpdate()V
[INFO] add method: setRunning()V
[INFO] add method: isRunning()Z
[INFO] add method: finishUpdate()V
[INFO] add method: notifyUserAlreadyRunning()V
[INFO] add method: WifiConnected()Z
[INFO] add method: notifyUserWifiOff()V
[INFO] add method: batteryLow()Z
[INFO] add method: notifyUserBatteryLow()V
[INFO] add method: notifyUser(Ljava/lang/String;)V
[INFO] add method: onDestroy()V
[INFO] add method: onBind(Landroid/content/Intent;)Landroid/os/IBinder;
[INFO] add method: startAutoUpdating()V
[INFO] add method: stopUpdate()V
[INFO] add method: stopAutoUpdating()V
[INFO] Context: startService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
#####################za.android.vdm.rssreaderza.android.vdm.rssreader.service.RSSFeedUpdaterService za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] ActivityManager: Scheduling start of Service "null"
[INFO] MessageQueue: *************** MSG #: 11 eventID:8 pathID:01
[INFO] ActivityThread: Processing message CREATE_SERVICE
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41740
[INFO] MessageQueue: *************** MSG #: 12 eventID:8 pathID:001
[INFO] ActivityThread: Processing message SERVICE_ARGS
[INFO] CheckPointListener: Checkpoint reached "startUpdate" for path(e_ID:8 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "checkRunning" for path(e_ID:8 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "checkBattery" for path(e_ID:8 p_id:001 threadname main)
[INFO] Context: registerReceiver(receiver=null filter=android.content.IntentFilter@42167 permission=null)
[INFO] ActivityManager: Registering null with IntentFilter [ action=android.intent.action.BATTERY_CHANGED]
[INFO] ActivityManager: Receiver == null so returning matching sticky Intent Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) }
[INFO] RSSFEED Update Service: Battery: 100.0
[INFO] CheckPointListener: Checkpoint reached "checkWifi" for path(e_ID:8 p_id:001 threadname main)
[INFO] Context: getSystemService(name=connectivity)
[INFO] RSSFEED Update Service: ActiveNetwork: WIFI
[INFO] RSSFEED Update Service: Wifi: not connected
[INFO] CheckPointListener: Checkpoint reached "WifiDown" for path(e_ID:8 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "notifyUser" for path(e_ID:8 p_id:001 threadname main)
[INFO] RSSFeedUpdaterService: Error updating, Wifi down
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:8 pathID:0011
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:8 pathID:00101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:8 pathID:001001
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:9 pathID:0 action:device.setWifi("ON")
[INFO] JPF_MessageQueue: Processing action "setWifi" on "device" on Window "za.android.vdm.rssreader.TimelineActivity"
Got state connected: true
[WARNING] ConnectivityManager: State change of Wifi ignored - Wifi already connected
[INFO] JPF_MessageQueue: *************** MSG #:8 eventID:10 pathID:0 action:device.setBattery("1%")
[INFO] JPF_MessageQueue: Processing action "setBattery" on "device" on Window "za.android.vdm.rssreader.TimelineActivity"
Got Battery state:1
[INFO] Context: sendStickyBroadcast(intent=Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) } ordered=false sticky=true permission=null
[INFO] Context: sendBroadcast(intent=Intent { act=android.intent.action.ACTION_POWER_DISCONNECTED flg=0x10000000 })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.ACTION_POWER_DISCONNECTED flg=0x10000000 } ordered=false sticky=false permission=null
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] []
[INFO] ActivityManager: Enqueue broadcast: android.intent.action.ACTION_POWER_DISCONNECTED replacePending=false
[INFO] ActivityManager: Processesing Next Broadcast 0 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] Context: sendBroadcast(intent=Intent { act=android.intent.action.BATTERY_LOW flg=0x10000000 })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_LOW flg=0x10000000 } ordered=false sticky=false permission=null
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] []
[INFO] ActivityManager: Enqueue broadcast: android.intent.action.BATTERY_LOW replacePending=false
[INFO] ActivityManager: Processesing Next Broadcast 0 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] JPF_MessageQueue: *************** MSG #:9 eventID:11 pathID:0 action:$buttonRefresh.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonRefresh" on Window "za.android.vdm.rssreader.TimelineActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonRefresh onClick null]
[INFO] Window: Dispatching $buttonRefresh.onClick
[INFO] Window: Trying::: buttonRefresh.null
[INFO] CheckPointListener: Checkpoint reached "update" for path(e_ID:11 p_id:0 threadname main)
[INFO] added class candidate: za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] used class: za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] add method: <init>()V
[INFO] add method: onCreate()V
[INFO] add method: onStartCommand(Landroid/content/Intent;II)I
[INFO] add method: runUpdate()V
[INFO] add method: setRunning()V
[INFO] add method: isRunning()Z
[INFO] add method: finishUpdate()V
[INFO] add method: notifyUserAlreadyRunning()V
[INFO] add method: WifiConnected()Z
[INFO] add method: notifyUserWifiOff()V
[INFO] add method: batteryLow()Z
[INFO] add method: notifyUserBatteryLow()V
[INFO] add method: notifyUser(Ljava/lang/String;)V
[INFO] add method: onDestroy()V
[INFO] add method: onBind(Landroid/content/Intent;)Landroid/os/IBinder;
[INFO] add method: startAutoUpdating()V
[INFO] add method: stopUpdate()V
[INFO] add method: stopAutoUpdating()V
[INFO] Context: startService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
#####################za.android.vdm.rssreaderza.android.vdm.rssreader.service.RSSFeedUpdaterService za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] ActivityManager: Scheduling start of Service "null"
[INFO] MessageQueue: *************** MSG #: 10 eventID:11 pathID:01
[INFO] ActivityThread: Processing message CREATE_SERVICE
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41740
[INFO] MessageQueue: *************** MSG #: 11 eventID:11 pathID:001
[INFO] ActivityThread: Processing message SERVICE_ARGS
[INFO] CheckPointListener: Checkpoint reached "startUpdate" for path(e_ID:11 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "checkRunning" for path(e_ID:11 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "checkBattery" for path(e_ID:11 p_id:001 threadname main)
[INFO] Context: registerReceiver(receiver=null filter=android.content.IntentFilter@42167 permission=null)
[INFO] ActivityManager: Registering null with IntentFilter [ action=android.intent.action.BATTERY_CHANGED]
[INFO] ActivityManager: Receiver == null so returning matching sticky Intent Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) }
[INFO] RSSFEED Update Service: Battery: 1.0
[INFO] CheckPointListener: Checkpoint reached "batteryLow" for path(e_ID:11 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "notifyUser" for path(e_ID:11 p_id:001 threadname main)
[INFO] RSSFeedUpdaterService: Error updating, battery too low
[INFO] MessageQueue: Enqueing stop Message. MSG #:12
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 12 eventID:11 pathID:0011
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 13 eventID:11 pathID:00101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 14 eventID:11 pathID:001001
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:12 pathID:0 action:device.setWifi("ON")
[INFO] JPF_MessageQueue: Processing action "setWifi" on "device" on Window "za.android.vdm.rssreader.TimelineActivity"
Got state connected: true
[WARNING] ConnectivityManager: State change of Wifi ignored - Wifi already connected
[INFO] JPF_MessageQueue: *************** MSG #:8 eventID:13 pathID:0 action:device.setBattery("100%")
[INFO] JPF_MessageQueue: Processing action "setBattery" on "device" on Window "za.android.vdm.rssreader.TimelineActivity"
Got Battery state:100
[INFO] Context: sendStickyBroadcast(intent=Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) } ordered=false sticky=true permission=null
[INFO] Context: sendBroadcast(intent=Intent { act=android.intent.action.ACTION_POWER_DISCONNECTED flg=0x10000000 })
[INFO] ActivityManager: Broadcast Intent { act=android.intent.action.ACTION_POWER_DISCONNECTED flg=0x10000000 } ordered=false sticky=false permission=null
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] []
[INFO] ActivityManager: Enqueue broadcast: android.intent.action.ACTION_POWER_DISCONNECTED replacePending=false
[INFO] ActivityManager: Processesing Next Broadcast 0 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] JPF_MessageQueue: *************** MSG #:9 eventID:14 pathID:0 action:$buttonRefresh.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonRefresh" on Window "za.android.vdm.rssreader.TimelineActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonRefresh onClick null]
[INFO] Window: Dispatching $buttonRefresh.onClick
[INFO] Window: Trying::: buttonRefresh.null
[INFO] CheckPointListener: Checkpoint reached "update" for path(e_ID:14 p_id:0 threadname main)
[INFO] added class candidate: za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] used class: za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] add method: <init>()V
[INFO] add method: onCreate()V
[INFO] add method: onStartCommand(Landroid/content/Intent;II)I
[INFO] add method: runUpdate()V
[INFO] add method: setRunning()V
[INFO] add method: isRunning()Z
[INFO] add method: finishUpdate()V
[INFO] add method: notifyUserAlreadyRunning()V
[INFO] add method: WifiConnected()Z
[INFO] add method: notifyUserWifiOff()V
[INFO] add method: batteryLow()Z
[INFO] add method: notifyUserBatteryLow()V
[INFO] add method: notifyUser(Ljava/lang/String;)V
[INFO] add method: onDestroy()V
[INFO] add method: onBind(Landroid/content/Intent;)Landroid/os/IBinder;
[INFO] add method: startAutoUpdating()V
[INFO] add method: stopUpdate()V
[INFO] add method: stopAutoUpdating()V
[INFO] Context: startService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
#####################za.android.vdm.rssreaderza.android.vdm.rssreader.service.RSSFeedUpdaterService za.android.vdm.rssreader.service.RSSFeedUpdaterService
[INFO] ActivityManager: Scheduling start of Service "null"
[INFO] MessageQueue: *************** MSG #: 10 eventID:14 pathID:01
[INFO] ActivityThread: Processing message CREATE_SERVICE
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41740
[INFO] MessageQueue: *************** MSG #: 11 eventID:14 pathID:001
[INFO] ActivityThread: Processing message SERVICE_ARGS
[INFO] CheckPointListener: Checkpoint reached "startUpdate" for path(e_ID:14 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "checkRunning" for path(e_ID:14 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "checkBattery" for path(e_ID:14 p_id:001 threadname main)
[INFO] Context: registerReceiver(receiver=null filter=android.content.IntentFilter@42167 permission=null)
[INFO] ActivityManager: Registering null with IntentFilter [ action=android.intent.action.BATTERY_CHANGED]
[INFO] ActivityManager: Receiver == null so returning matching sticky Intent Intent { act=android.intent.action.BATTERY_CHANGED flg=0x60000000 (has extras) }
[INFO] RSSFEED Update Service: Battery: 100.0
[INFO] CheckPointListener: Checkpoint reached "checkWifi" for path(e_ID:14 p_id:001 threadname main)
[INFO] Context: getSystemService(name=connectivity)
[INFO] RSSFEED Update Service: ActiveNetwork: WIFI
[INFO] RSSFEED Update Service: Wifi: connected
[INFO] CheckPointListener: Checkpoint reached "runUpdate" for path(e_ID:14 p_id:001 threadname main)
[INFO] CheckPointListener: Checkpoint reached "setRunning" for path(e_ID:14 p_id:001 threadname main)
[INFO] added class candidate: za.android.vdm.rssreader.service.UpdaterThread
[INFO] used class: za.android.vdm.rssreader.service.UpdaterThread
[INFO] add method: <init>(Landroid/content/Context;)V
[INFO] add method: run()V
[INFO] add method: parseRSSFeedUpdates(Ljava/util/List;IJ)J
[INFO] add method: storeStatusUpdates(Ljava/util/List;J)V
[INFO] add method: notifyTimelineActivity(Ljava/util/List;J)V
[INFO] CheckPointListener: Checkpoint reached "getUpdates" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSfeedXMLParser
[INFO] used class: za.android.vdm.rssreader.models.RSSfeedXMLParser
[INFO] add method: <init>()V
[INFO] add method: startDocument()V
[INFO] add method: endDocument()V
[INFO] add method: characters([CII)V
[INFO] add method: startElement(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Lorg/xml/sax/Attributes;)V
[INFO] add method: endElement(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)V
[INFO] add method: convertDateToLong(Ljava/lang/String;)J
[INFO] add method: getFeed()Lza/android/vdm/rssreader/models/RSSFeed;
[INFO] add method: getFeedItems()Ljava/util/List;
[INFO] add method: <clinit>()V
[INFO] DatabaseInterface: getRSSFeeds()
[INFO] SQLiteDatabase: Querying null from rssfeed
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, last_time_inserted]
[INFO] DatabaseInterface: getRSSFeeds method returning android.database.sqlite.AndroidCursor@47768
[SEVERE] UpdaterThread: Could not retrieve rss items from http://feeds.feedburner.com/Mobilecrunch.rss
java.io.IOException: Could not open Url
	at java.net.URL.openStream(URL.java:20)
	at za.android.vdm.rssreader.service.UpdaterThread.run(UpdaterThread.java:80)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] MessageQueue: Enqueing stop Message. MSG #:12
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00101
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0010001
[INFO] SAXParserr: Parsing url RSS feed at http://feeds.feedburner.com/Mobilecrunch.rss 
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSBase
[INFO] used class: za.android.vdm.rssreader.models.RSSBase
[INFO] add method: <init>()V
[INFO] add method: getId()I
[INFO] add method: setId(I)V
[INFO] add method: getTitle()Ljava/lang/String;
[INFO] add method: setTitle(Ljava/lang/String;)V
[INFO] add method: getDescription()Ljava/lang/String;
[INFO] add method: setDescription(Ljava/lang/String;)V
[INFO] add method: getLink()Ljava/lang/String;
[INFO] add method: setLink(Ljava/lang/String;)V
[INFO] add method: getPubdate()J
[INFO] add method: setPubdate(J)V
[INFO] add method: toString()Ljava/lang/String;
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSFeed
[INFO] used class: za.android.vdm.rssreader.models.RSSFeed
[INFO] add method: <init>()V
[INFO] add method: getTimeInserted()J
[INFO] add method: setTimeInserted(J)V
[INFO] add method: toString()Ljava/lang/String;
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSItem
[INFO] used class: za.android.vdm.rssreader.models.RSSItem
[INFO] add method: <init>()V
[INFO] add method: getRssfeed_id()I
[INFO] add method: setRssfeed_id(I)V
[INFO] add method: toString()Ljava/lang/String;
[INFO] UpdaterThread: Parsed 2 items from RSSfeed TechCrunch
[INFO] CheckPointListener: Checkpoint reached "parseFeed" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] UpdaterThread: 2 new items in RSSFeed.
[INFO] CheckPointListener: Checkpoint reached "storeInDB" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] DatabaseInterface: Inserting new RSSFeed items in db.
[INFO] SQLiteDatabase: Inserting value 50M Matches into rssitem
[INFO] exposure CG setting element in array [Ljava.util.HashMap$Entry;@915 to java.util.HashMap$Entry@15a0
[INFO] DatabaseInterface: Inserting new RSSFeed items in db.
[INFO] SQLiteDatabase: Inserting value Microsoft A into rssitem
[INFO] CheckPointListener: Checkpoint reached "notifyTimelineActivity" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] Context: sendBroadcast(intent=Intent { act=com.vdm.blogger.NEW_STATUS (has extras) } permission=com.vdm.blogger.RECEIVE_TIMELINE_NOTIFICATIONS)
[INFO] ActivityManager: Broadcast Intent { act=com.vdm.blogger.NEW_STATUS (has extras) } ordered=false sticky=false permission=com.vdm.blogger.RECEIVE_TIMELINE_NOTIFICATIONS
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] [BroadcastFilter{a043 ReceiverList{a045 }}]
[INFO] ActivityManager: Enqueue broadcast: com.vdm.blogger.NEW_STATUS replacePending=false
[INFO] ActivityManager: Enqueueing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}: prev had 0
[INFO] ActivityManager: Processesing Next Broadcast 1 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Processing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Delivering non-ordered to registered BroadcastFilter{a043 ReceiverList{a045 }}: BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] CheckPointListener: Checkpoint reached "getUpdates" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSfeedXMLParser
[INFO] used class: za.android.vdm.rssreader.models.RSSfeedXMLParser
[INFO] add method: <init>()V
[INFO] add method: startDocument()V
[INFO] add method: endDocument()V
[INFO] add method: characters([CII)V
[INFO] add method: startElement(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Lorg/xml/sax/Attributes;)V
[INFO] add method: endElement(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)V
[INFO] add method: convertDateToLong(Ljava/lang/String;)J
[INFO] add method: getFeed()Lza/android/vdm/rssreader/models/RSSFeed;
[INFO] add method: getFeedItems()Ljava/util/List;
[INFO] add method: <clinit>()V
[INFO] DatabaseInterface: getRSSFeeds()
[INFO] SQLiteDatabase: Querying null from rssfeed
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, last_time_inserted]
[INFO] DatabaseInterface: getRSSFeeds method returning android.database.sqlite.AndroidCursor@47768
[SEVERE] UpdaterThread: Could not retrieve rss items from http://feeds.feedburner.com/Mobilecrunch.rss
java.io.IOException: Could not open Url
	at java.net.URL.openStream(URL.java:20)
	at za.android.vdm.rssreader.service.UpdaterThread.run(UpdaterThread.java:80)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] SAXParserr: Parsing url RSS feed at http://feeds.feedburner.com/Mobilecrunch.rss 
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSBase
[INFO] used class: za.android.vdm.rssreader.models.RSSBase
[INFO] add method: <init>()V
[INFO] add method: getId()I
[INFO] add method: setId(I)V
[INFO] add method: getTitle()Ljava/lang/String;
[INFO] add method: setTitle(Ljava/lang/String;)V
[INFO] add method: getDescription()Ljava/lang/String;
[INFO] add method: setDescription(Ljava/lang/String;)V
[INFO] add method: getLink()Ljava/lang/String;
[INFO] add method: setLink(Ljava/lang/String;)V
[INFO] add method: getPubdate()J
[INFO] add method: setPubdate(J)V
[INFO] add method: toString()Ljava/lang/String;
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSFeed
[INFO] used class: za.android.vdm.rssreader.models.RSSFeed
[INFO] add method: <init>()V
[INFO] add method: getTimeInserted()J
[INFO] add method: setTimeInserted(J)V
[INFO] add method: toString()Ljava/lang/String;
[INFO] added class candidate: za.android.vdm.rssreader.models.RSSItem
[INFO] used class: za.android.vdm.rssreader.models.RSSItem
[INFO] add method: <init>()V
[INFO] add method: getRssfeed_id()I
[INFO] add method: setRssfeed_id(I)V
[INFO] add method: toString()Ljava/lang/String;
[INFO] UpdaterThread: Parsed 2 items from RSSfeed TechCrunch
[INFO] CheckPointListener: Checkpoint reached "parseFeed" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] UpdaterThread: 2 new items in RSSFeed.
[INFO] CheckPointListener: Checkpoint reached "storeInDB" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] DatabaseInterface: Inserting new RSSFeed items in db.
[INFO] SQLiteDatabase: Inserting value 50M Matches into rssitem
[INFO] exposure CG setting element in array [Ljava.util.HashMap$Entry;@915 to java.util.HashMap$Entry@15a0
[INFO] DatabaseInterface: Inserting new RSSFeed items in db.
[INFO] SQLiteDatabase: Inserting value Microsoft A into rssitem
[INFO] CheckPointListener: Checkpoint reached "notifyTimelineActivity" for path(e_ID:14 p_id:0011 threadname RSSUpdaterThread)
[INFO] Context: sendBroadcast(intent=Intent { act=com.vdm.blogger.NEW_STATUS (has extras) } permission=com.vdm.blogger.RECEIVE_TIMELINE_NOTIFICATIONS)
[INFO] ActivityManager: Broadcast Intent { act=com.vdm.blogger.NEW_STATUS (has extras) } ordered=false sticky=false permission=com.vdm.blogger.RECEIVE_TIMELINE_NOTIFICATIONS
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] [BroadcastFilter{a043 ReceiverList{a045 }}]
[INFO] ActivityManager: Enqueue broadcast: com.vdm.blogger.NEW_STATUS replacePending=false
[INFO] ActivityManager: Enqueueing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}: prev had 0
[INFO] ActivityManager: Processesing Next Broadcast 1 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Processing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Delivering non-ordered to registered BroadcastFilter{a043 ReceiverList{a045 }}: BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Broadcast Intent { act=com.vdm.blogger.NEW_STATUS (has extras) } ordered=false sticky=false permission=com.vdm.blogger.RECEIVE_TIMELINE_NOTIFICATIONS
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] [BroadcastFilter{a043 ReceiverList{a045 }}]
[INFO] ActivityManager: Enqueue broadcast: com.vdm.blogger.NEW_STATUS replacePending=false
[INFO] ActivityManager: Enqueueing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}: prev had 0
[INFO] ActivityManager: Processesing Next Broadcast 1 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Processing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Delivering non-ordered to registered BroadcastFilter{a043 ReceiverList{a045 }}: BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Broadcast Intent { act=com.vdm.blogger.NEW_STATUS (has extras) } ordered=false sticky=false permission=com.vdm.blogger.RECEIVE_TIMELINE_NOTIFICATIONS
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] [BroadcastFilter{a043 ReceiverList{a045 }}]
[INFO] ActivityManager: Enqueue broadcast: com.vdm.blogger.NEW_STATUS replacePending=false
[INFO] ActivityManager: Enqueueing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}: prev had 0
[INFO] ActivityManager: Processesing Next Broadcast 1 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Processing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Delivering non-ordered to registered BroadcastFilter{a043 ReceiverList{a045 }}: BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] MessageQueue: Enqueing stop Message. MSG #:13
[INFO] ActivityManager: Scheduling finish of Activity "za.android.vdm.rssreader.TimelineActivity"
[INFO] MessageQueue: *************** MSG #: 13 eventID:14 pathID:001111
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onPause()
[INFO] TimelineActivity: onPause - unregister receiver
[INFO] MessageQueue: *************** MSG #: 14 eventID:14 pathID:0011101
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onStop()
[INFO] TimelineActivity: onStop
[INFO] Context: unregisterReceiver(receiver=za.android.vdm.rssreader.TimelineActivity$TimelineReceiver@41103)
[INFO] Context: stopService(Intent=Intent { cmp=za.android.vdm.rssreader/.service.RSSFeedUpdaterService })
[INFO] ActivityManager: Scheduling stop of Service "null"
[INFO] Activity: za.android.vdm.rssreader.TimelineActivity.onDestroy()
[INFO] TimelineActivity: onDestroy
[INFO] MessageQueue: *************** MSG #: 15 eventID:14 pathID:00111001
[INFO] ActivityManager: Broadcast Intent { act=com.vdm.blogger.NEW_STATUS (has extras) } ordered=false sticky=false permission=com.vdm.blogger.RECEIVE_TIMELINE_NOTIFICATIONS
package receiversActivityInfo{a881 za.android.vdm.rssreader.receivers.NetworkReceiver}
p.name[android.content.IntentFilter@43119]
[INFO] ActivityManager: Found BR to deliver to [] [BroadcastFilter{a043 ReceiverList{a045 }}]
[INFO] ActivityManager: Enqueue broadcast: com.vdm.blogger.NEW_STATUS replacePending=false
[INFO] ActivityManager: Enqueueing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}: prev had 0
[INFO] ActivityManager: Processesing Next Broadcast 1 broadcasts, 0 ordered broadcasts
[INFO] ActivityManager: Processing parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Delivering non-ordered to registered BroadcastFilter{a043 ReceiverList{a045 }}: BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Done with parallel broadcast BroadcastRecord{bde9 com.vdm.blogger.NEW_STATUS}
[INFO] ActivityManager: Get next Ordered Broadcast null
[INFO] DatabaseInterface: InsertOrIgnore feed: TechCrunch » Mobile
[INFO] SQLiteDatabase: Executing SQL update rssfeed set title='TechCrunch » Mobile', last_time_inserted=1, description='Startup and Technology News' where _id = 0; 
[INFO] MessageQueue: *************** MSG #: 12 eventID:14 pathID:00111
[INFO] BroadcastReceiver: za.android.vdm.rssreader.TimelineActivity$TimelineReceiver.onReceive with Intent { act=com.vdm.blogger.NEW_STATUS (has extras) }
[INFO] TimelineReceiver: received broadcast for new status updates
[INFO] CheckPointListener: Checkpoint reached "loadFromDB" for path(e_ID:14 p_id:00111 threadname main)
[INFO] DatabaseInterface: Looking up the RSSFeed Items in the database.
[INFO] SQLiteDatabase: Querying null from rssitem
[INFO] SQLiteDatabase: Gotten all Columns: [_id, title, description, link, pub_date, feed_id]
[INFO] TimelineReceiver: Got cursorandroid.database.sqlite.AndroidCursor@48393 with items 2
[INFO] CheckPointListener: Checkpoint reached "updateListView" for path(e_ID:14 p_id:00111 threadname main)
[INFO] TimelineReceiver: Creating new Adapter
[INFO] added class candidate: za.android.vdm.rssreader.TimelineAdapter
[INFO] used class: za.android.vdm.rssreader.TimelineAdapter
[INFO] add method: <init>(Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: bindView(Landroid/view/View;Landroid/content/Context;Landroid/database/Cursor;)V
[INFO] add method: <clinit>()V
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)
[INFO] CheckPointListener: Checkpoint reached "finishUpdate" for path(e_ID:14 p_id:00110 threadname RSSUpdaterThread)

====================================================== coverage statistics

-------------------------------------------- class coverage ------------------------------------------------
bytecode            line                basic-block         branch              methods             location
------------------------------------------------------------------------------------------------------------
0.84 (37/44)        0.73 (8/11)         0.82 (14/17)         -                  0.80 (4/5)          za.android.vdm.rssreader.RSSReaderApplication
  0.00 (0/7)          0.00 (0/3)          0.00 (0/3)           -                   -                  onTerminate()
  1.00 (6/6)          1.00 (2/2)          1.00 (2/2)           -                   -                  <clinit>()
  1.00 (3/3)          1.00 (1/1)          1.00 (2/2)           -                   -                  <init>()
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  getDatabase()
  1.00 (25/25)        1.00 (4/4)          1.00 (9/9)           -                   -                  onCreate()
0.93 (159/171)      0.89 (40/45)        0.95 (53/56)        0.00 (0/2)          1.00 (11/11)        za.android.vdm.rssreader.TimelineActivity
  0.50 (1/2)           -                  1.00 (1/1)           -                   -                  main(String[])
  0.68 (23/34)        0.44 (4/9)          0.70 (7/10)         0.00 (0/2)           -                  updateListView(Cursor)
  1.00 (6/6)          1.00 (3/3)          1.00 (2/2)           -                   -                  <init>()
  1.00 (22/22)        1.00 (3/3)          1.00 (10/10)         -                   -                  loadRSSItemsFromDB()
  1.00 (11/11)        1.00 (4/4)          1.00 (4/4)           -                   -                  onCreate(Bundle)
  1.00 (7/7)          1.00 (3/3)          1.00 (3/3)           -                   -                  onDestroy()
  1.00 (7/7)          1.00 (3/3)          1.00 (3/3)           -                   -                  onPause()
  1.00 (7/7)          1.00 (3/3)          1.00 (3/3)           -                   -                  onResume()
  1.00 (53/53)        1.00 (10/10)        1.00 (12/12)         -                   -                  onStart()
  1.00 (13/13)        1.00 (5/5)          1.00 (5/5)           -                   -                  onStop()
  1.00 (9/9)          1.00 (2/2)          1.00 (3/3)           -                   -                  stopUpdatingService()
1.00 (17/17)        1.00 (3/3)          1.00 (5/5)           -                  1.00 (2/2)          za.android.vdm.rssreader.TimelineActivity$1
  1.00 (6/6)          1.00 (1/1)          1.00 (2/2)           -                   -                  <init>(TimelineActivity)
  1.00 (11/11)        1.00 (2/2)          1.00 (3/3)           -                   -                  onClick(View)
1.00 (19/19)        1.00 (5/5)          1.00 (6/6)           -                  1.00 (2/2)          za.android.vdm.rssreader.TimelineActivity$TimelineReceiver
  1.00 (6/6)          1.00 (1/1)          1.00 (2/2)           -                   -                  <init>(TimelineActivity)
  1.00 (13/13)        1.00 (4/4)          1.00 (4/4)           -                   -                  onReceive(Context,Intent)
0.42 (35/84)        0.36 (5/14)         0.19 (4/21)          -                  0.67 (2/3)          za.android.vdm.rssreader.TimelineAdapter
  0.00 (0/49)         0.00 (0/9)          0.00 (0/17)          -                   -                  bindView(View,Context,Cursor)
  1.00 (23/23)        1.00 (2/2)          1.00 (1/1)           -                   -                  <clinit>()
  1.00 (12/12)        1.00 (3/3)          1.00 (3/3)           -                   -                  <init>(Context,Cursor)
0.58 (46/80)        0.83 (19/23)        0.42 (10/24)         -                  0.75 (9/12)         za.android.vdm.rssreader.models.RSSBase
  0.00 (0/3)          0.00 (0/1)          0.00 (0/1)           -                   -                  getId()
  0.00 (0/4)          0.00 (0/2)          0.00 (0/1)           -                   -                  setId(int)
  0.00 (0/27)         0.00 (0/1)          0.00 (0/12)          -                   -                  toString()
  1.00 (18/18)        1.00 (7/7)          1.00 (2/2)           -                   -                  <init>()
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  getDescription()
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  getLink()
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  getPubdate()
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  getTitle()
  1.00 (4/4)          1.00 (2/2)          1.00 (1/1)           -                   -                  setDescription(String)
  1.00 (4/4)          1.00 (2/2)          1.00 (1/1)           -                   -                  setLink(String)
  1.00 (4/4)          1.00 (2/2)          1.00 (1/1)           -                   -                  setPubdate(long)
  1.00 (4/4)          1.00 (2/2)          1.00 (1/1)           -                   -                  setTitle(String)
0.15 (6/40)         0.33 (2/6)          0.10 (2/20)          -                  0.25 (1/4)          za.android.vdm.rssreader.models.RSSFeed
  0.00 (0/3)          0.00 (0/1)          0.00 (0/1)           -                   -                  getTimeInserted()
  0.00 (0/4)          0.00 (0/2)          0.00 (0/1)           -                   -                  setTimeInserted(long)
  0.00 (0/27)         0.00 (0/1)          0.00 (0/16)          -                   -                  toString()
  1.00 (6/6)          1.00 (2/2)          1.00 (2/2)           -                   -                  <init>()
0.15 (6/40)         0.33 (2/6)          0.11 (2/19)          -                  0.25 (1/4)          za.android.vdm.rssreader.models.RSSItem
  0.00 (0/3)          0.00 (0/1)          0.00 (0/1)           -                   -                  getRssfeed_id()
  0.00 (0/4)          0.00 (0/2)          0.00 (0/1)           -                   -                  setRssfeed_id(int)
  0.00 (0/27)         0.00 (0/1)          0.00 (0/15)          -                   -                  toString()
  1.00 (6/6)          1.00 (2/2)          1.00 (2/2)           -                   -                  <init>()
1.00 (157/157)      0.98 (42/43)        1.00 (56/56)        0.90 (9/10)         1.00 (10/10)        za.android.vdm.rssreader.models.RSSfeedXMLParser
  1.00 (4/4)          1.00 (1/1)          1.00 (2/2)           -                   -                  <clinit>()
  1.00 (18/18)        1.00 (7/7)          1.00 (2/2)           -                   -                  <init>()
  1.00 (13/13)        1.00 (3/3)          1.00 (3/3)           -                   -                  characters(char[],int,int)
  1.00 (2/2)          1.00 (1/1)          1.00 (1/1)           -                   -                  convertDateToLong(String)
  1.00 (1/1)          1.00 (1/1)          1.00 (1/1)           -                   -                  endDocument()
  1.00 (78/78)        0.94 (17/18)        1.00 (35/35)        0.89 (8/9)           -                  endElement(String,String,String)
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  getFeed()
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  getFeedItems()
  1.00 (19/19)        1.00 (5/5)          1.00 (4/4)           -                   -                  startDocument()
  1.00 (16/16)        1.00 (5/5)          1.00 (6/6)          1.00 (1/1)           -                  startElement(String,String,String,Attributes)
0.64 (179/280)      0.64 (38/59)        0.58 (52/89)        0.00 (0/1)          0.78 (7/9)          za.android.vdm.rssreader.provider.DatabaseInterface
  0.00 (0/26)         0.00 (0/5)          0.00 (0/6)           -                   -                  clearData()
  0.00 (0/11)         0.00 (0/4)          0.00 (0/4)          0.00 (0/1)           -                  close()
  0.59 (26/44)        0.70 (7/10)         0.43 (6/14)          -                   -                  insertFeedItems(ContentValues)
  0.65 (33/51)        0.73 (8/11)         0.43 (6/14)          -                   -                  getRSSFeedUpdates()
  0.71 (44/62)        0.75 (9/12)         0.58 (11/19)         -                   -                  getRSSFeeds()
  0.84 (51/61)        0.70 (7/10)         0.88 (21/24)         -                   -                  updatefeed(int,String,String,long)
  1.00 (4/4)          1.00 (1/1)          1.00 (2/2)           -                   -                  <clinit>()
  1.00 (19/19)        1.00 (5/5)          1.00 (5/5)           -                   -                  <init>(Context)
  1.00 (2/2)          1.00 (1/1)          1.00 (1/1)           -                   -                  access$000()
0.74 (48/65)        0.76 (13/17)        0.74 (14/19)         -                  0.67 (2/3)          za.android.vdm.rssreader.provider.DatabaseInterface$DatabaseManager
  0.00 (0/17)         0.00 (0/4)          0.00 (0/5)           -                   -                  onUpgrade(SQLiteDatabase,int,int)
  1.00 (10/10)        1.00 (3/3)          1.00 (2/2)           -                   -                  <init>(DatabaseInterface,Context)
  1.00 (38/38)        1.00 (10/10)        1.00 (12/12)         -                   -                  onCreate(SQLiteDatabase)
0.72 (33/46)        0.55 (6/11)         0.72 (13/18)        0.00 (0/5)          1.00 (2/2)          za.android.vdm.rssreader.receivers.NetworkReceiver
  0.68 (27/40)        0.44 (4/9)          0.69 (11/16)        0.00 (0/5)           -                  onReceive(Context,Intent)
  1.00 (6/6)          1.00 (2/2)          1.00 (2/2)           -                   -                  <init>()
0.70 (145/208)      0.56 (36/64)        0.63 (51/81)        0.00 (0/7)          0.56 (10/18)        za.android.vdm.rssreader.service.RSSFeedUpdaterService
  0.00 (0/6)          0.00 (0/2)          0.00 (0/3)           -                   -                  notifyUser(String)
  0.00 (0/8)          0.00 (0/3)          0.00 (0/3)           -                   -                  notifyUserAlreadyRunning()
  0.00 (0/8)          0.00 (0/3)          0.00 (0/3)           -                   -                  notifyUserBatteryLow()
  0.00 (0/8)          0.00 (0/3)          0.00 (0/3)           -                   -                  notifyUserWifiOff()
  0.00 (0/2)          0.00 (0/1)          0.00 (0/1)           -                   -                  onBind(Intent)
  0.00 (0/11)         0.00 (0/5)          0.00 (0/5)           -                   -                  onDestroy()
  0.00 (0/1)          0.00 (0/1)          0.00 (0/1)           -                   -                  stopAutoUpdating()
  0.00 (0/1)          0.00 (0/1)          0.00 (0/1)           -                   -                  stopUpdate()
  0.72 (23/32)        0.70 (7/10)         0.63 (10/16)        0.00 (0/3)           -                  onStartCommand(Intent,int,int)
  0.85 (40/47)        0.55 (6/11)         0.84 (16/19)        0.00 (0/3)           -                  WifiConnected()
  0.96 (43/45)        0.88 (7/8)          0.92 (11/12)        0.00 (0/1)           -                  batteryLow()
  1.00 (6/6)          1.00 (2/2)          1.00 (2/2)           -                   -                  <init>()
  1.00 (4/4)          1.00 (2/2)          1.00 (1/1)           -                   -                  finishUpdate()
  1.00 (3/3)          1.00 (1/1)          1.00 (1/1)           -                   -                  isRunning()
  1.00 (9/9)          1.00 (4/4)          1.00 (4/4)           -                   -                  onCreate()
  1.00 (12/12)        1.00 (4/4)          1.00 (4/4)           -                   -                  runUpdate()
  1.00 (4/4)          1.00 (2/2)          1.00 (1/1)           -                   -                  setRunning()
  1.00 (1/1)          1.00 (1/1)          1.00 (1/1)           -                   -                  startAutoUpdating()
0.98 (309/314)      0.88 (61/69)        0.97 (116/119)      0.38 (3/8)          1.00 (5/5)          za.android.vdm.rssreader.service.UpdaterThread
  0.97 (33/34)        0.80 (4/5)          0.93 (13/14)        0.00 (0/1)           -                  notifyTimelineActivity(List,long)
  0.97 (140/144)      0.85 (28/33)        0.96 (51/53)        0.33 (1/3)           -                  run()
  1.00 (18/18)        1.00 (5/5)          1.00 (6/6)           -                   -                  <init>(Context)
  1.00 (92/92)        0.90 (18/20)        1.00 (36/36)        0.33 (1/3)           -                  parseRSSFeedUpdates(List,int,long)
  1.00 (26/26)        1.00 (6/6)          1.00 (10/10)        1.00 (1/1)           -                  storeStatusUpdates(List,long)

------------------------------------------------------------------------------------------------------------
0.76 (1196/1565)    0.74 (280/376)      0.72 (398/550)      0.36 (12/33)        0.76 (68/90)        1.00 (14/14)       total

====================================================== results
no errors detected

====================================================== statistics
elapsed time:       00:00:06
states:             new=2166,visited=2074,backtracked=4240,end=67
search:             maxDepth=301,constraints=0
choice generators:  thread=2160 (signal=0,lock=243,sharedRef=1827,threadApi=23,reschedule=67), data=3
heap:               new=30941,released=24503,maxLive=3237,gcCycles=3854
instructions:       604643
max memory:         453MB
loaded code:        classes=238,methods=4354

====================================================== search finished: 12/21/16 1:46 AM
```