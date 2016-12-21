```java
brew install gradle
bash gradlew build
```

Download android sdk via android studio  & get your user path
```
/Users/micklin/Library/Android/sdk
```
add to ~/.bash_profile
```java
export ANDROID_HOME=/Users/micklin/Library/Android/sdk/
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools:$ANDROID_HOME/build-tools
```
```java
[INFO] not a valid source root: /home/jiayu/projects/jpf-android/jpf-android/src/examples
[INFO] watching for autoload annotation @gov.nasa.jpf.Const
[INFO] watching for autoload annotation @gov.nasa.jpf.NonNull
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-android/build/examples
[WARNING] unknown classpath element: /home/jiayu/projects/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar
[INFO] collected system classpath: /home/jiayu/projects/jpf-android/jpf-android/../Applications/Calculator/build/classes/release:/home/jiayu/projects/jpf-android/jpf-android/../Applications/Calculator/libs/EvalEx-1.0.jar:/home/jiayu/projects/jpf-android/jpf-android/build/jpf-android-classes.jar:/home/jiayu/projects/jpf-android/jpf-android/lib/android.jar:/home/jiayu/projects/jpf-android/jpf-nhandler/build/examples:/home/jiayu/projects/jpf-android/jpf-core/build/jpf-classes.jar:/home/jiayu/projects/jpf-android/jpf-core/build/examples:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/resources.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/rt.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jsse.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/jce.jar:/home/jiayu/Desktop/jdk1.7.0_01/jre/lib/charsets.jar
[INFO] BFS Search
[INFO] VMListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@43f3bb61
[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@54334eca
[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@7479daf5
[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@6c164690
[INFO] added class candidate: com.example.calculator.CalculatorActivity
[INFO] used class: com.example.calculator.CalculatorActivity
[INFO] add method: <init>()V
[INFO] add method: setupGUI()V
[INFO] add method: restoreState()V
[INFO] add method: onClick(Landroid/view/View;)V
[INFO] add method: clearDisplay()V
[INFO] add method: calculate(Ljava/lang/String;)V
[INFO] add method: updateDisplay(Ljava/lang/String;Ljava/lang/String;)V
[INFO] add method: showError(Ljava/lang/Exception;)V
[INFO] add method: startNextActivity()V
[INFO] add method: expressionButtonPressed(Ljava/lang/String;)V
[INFO] add method: getState()Landroid/os/Bundle;
[INFO] main() method injected into class: com.example.calculator.SimpleActivity
[INFO] added class candidate: com.example.calculator.SimpleActivity
[INFO] used class: com.example.calculator.SimpleActivity
[INFO] add method: <init>()V
[INFO] add method: onCreate(Landroid/os/Bundle;)V
[INFO] add method: startNextActivity()V
[INFO] add method: main([Ljava/lang/String;)V
JavaPathfinder v7.0 (rev ${version}) - (C) RIACS/NASA Ames Research Center


====================================================== system under test
com.example.calculator.SimpleActivity.main()

====================================================== search started: 12/20/16 8:10 PM
[INFO] ServiceManager: Starting up the Android ServiceManager...0
Project path: /home/jiayu/projects/jpf-android/jpf-android/../Applications/Calculator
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
[INFO] SearchListener added: gov.nasa.jpf.util.StateExtensionListener@43655aac
[INFO] ScriptEnvironment: Running script /home/jiayu/projects/jpf-android/Applications/Calculator/src/TestCalculator2.es
[WARNING] ChecklistManager: Checklist verification not active.
[WARNING] Handler: The following Handler class should be static or leaks might occur: android.app.ActivityThread.H
[INFO] ActivityThread: Ready!
[INFO] Looper: Starting Looper
[INFO] MessageQueue: *************** MSG #: 0 eventID:0 pathID:01
[INFO] ActivityThread: Processing message BIND_APPLICATION
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41835
[INFO] JPF_MessageQueue: *************** MSG #:1 eventID:1 pathID:0 action:@startIntent.setComponent("com.example.calculator.SimpleActivity")
[INFO] JPF_MessageQueue: Processing action "setComponent" on "@startIntent" on Window "default"
[INFO] JPF_MessageQueue: *************** MSG #:2 eventID:2 pathID:0 action:startActivity("@startIntent")
[INFO] JPF_MessageQueue: Processing action "startActivity" on "null" on Window "default"
[INFO] ActivityManager: Scheduling launch of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 3 eventID:2 pathID:01
[INFO] ActivityThread: Processing message LAUNCH_ACTIVITY
TESTINGnull
[INFO] Activity: Constucting Activity com.example.calculator.SimpleActivity
[INFO] ActivityThread: Performing launch of ActivityRecord{no component name}
[INFO] Context: Creating new Context.
[INFO] Context: Setting up Context with Resources=android.content.res.Resources@41835
[INFO] Activity: com.example.calculator.SimpleActivity.attach()
[INFO] Window: Creating new Window for com.example.calculator.SimpleActivity
[INFO] Window: Creating new LayouInflator
[INFO] Context: getSystemService(name=layout_inflater)
[INFO] Activity: com.example.calculator.SimpleActivity.onCreate()
[INFO] Loaded layout file /home/jiayu/projects/jpf-android/jpf-android/../Applications/Calculator/build/res/all/release/layout/simple_activity.xml
[WARNING] LayoutInflator could not find ViewID for: linearlayout_2101230485
[WARNING] LayoutInflator could not find ViewID for: linearlayout_12186480
[WARNING] LayoutInflator could not find ViewID for: linearlayout_807222895
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1599882933
[WARNING] LayoutInflator could not find ViewID for: linearlayout_853170820
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1743917980
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1026519892
[WARNING] LayoutInflator could not find ViewID for: linearlayout_1906632435
[INFO] max transition length exceeded, breaking transition on iload 5
[INFO] Activity: com.example.calculator.SimpleActivity.onStart()
[INFO] Activity: com.example.calculator.SimpleActivity.onPostCreate()
[INFO] Activity: com.example.calculator.SimpleActivity.onResume()
[INFO] Activity: com.example.calculator.SimpleActivity.onPostResume()
[INFO] WindowManager: null ----> Window [name=com.example.calculator.SimpleActivity, mTitleView=null, mTitle=null]
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:3 pathID:0 action:$button0.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button0" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button0 onClick null]
[INFO] Window: Dispatching $button0.onClick
[INFO] Window: Trying::: button0.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:4 pathID:0 action:$button1.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button1" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button1 onClick null]
[INFO] Window: Dispatching $button1.onClick
[INFO] Window: Trying::: button1.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:5 pathID:0 action:$button2.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button2" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button2 onClick null]
[INFO] Window: Dispatching $button2.onClick
[INFO] Window: Trying::: button2.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:6 pathID:0 action:$button3.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button3" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button3 onClick null]
[INFO] Window: Dispatching $button3.onClick
[INFO] Window: Trying::: button3.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:7 pathID:0 action:$button4.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button4" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button4 onClick null]
[INFO] Window: Dispatching $button4.onClick
[INFO] Window: Trying::: button4.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:8 pathID:0 action:$button5.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button5" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button5 onClick null]
[INFO] Window: Dispatching $button5.onClick
[INFO] Window: Trying::: button5.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:9 pathID:0 action:$button6.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button6" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button6 onClick null]
[INFO] Window: Dispatching $button6.onClick
[INFO] Window: Trying::: button6.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:10 pathID:0 action:$button7.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button7" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button7 onClick null]
[INFO] Window: Dispatching $button7.onClick
[INFO] Window: Trying::: button7.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:11 pathID:0 action:$button8.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button8" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button8 onClick null]
[INFO] Window: Dispatching $button8.onClick
[INFO] Window: Trying::: button8.null
[INFO] JPF_MessageQueue: *************** MSG #:4 eventID:12 pathID:0 action:$button9.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button9" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button9 onClick null]
[INFO] Window: Dispatching $button9.onClick
[INFO] Window: Trying::: button9.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:13 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:14 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:15 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:16 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:17 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:18 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:19 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:20 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:21 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:22 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:23 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:24 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:25 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:26 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:27 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:28 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:29 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:30 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:31 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:32 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:33 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:34 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:35 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:36 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:37 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:38 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:39 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:40 pathID:0 action:$buttonMinus.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMinus" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMinus onClick null]
[INFO] Window: Dispatching $buttonMinus.onClick
[INFO] Window: Trying::: buttonMinus.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:41 pathID:0 action:$buttonMul.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonMul" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonMul onClick null]
[INFO] Window: Dispatching $buttonMul.onClick
[INFO] Window: Trying::: buttonMul.null
[INFO] JPF_MessageQueue: *************** MSG #:5 eventID:42 pathID:0 action:$buttonDiv.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonDiv" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonDiv onClick null]
[INFO] Window: Dispatching $buttonDiv.onClick
[INFO] Window: Trying::: buttonDiv.null
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:43 pathID:0 action:$button0.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button0" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button0 onClick null]
[INFO] Window: Dispatching $button0.onClick
[INFO] Window: Trying::: button0.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:44 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-0=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:44 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:44 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:44 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:45 pathID:0 action:$button1.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button1" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button1 onClick null]
[INFO] Window: Dispatching $button1.onClick
[INFO] Window: Trying::: button1.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:46 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-1=-1
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:46 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:46 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:46 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:47 pathID:0 action:$button2.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button2" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button2 onClick null]
[INFO] Window: Dispatching $button2.onClick
[INFO] Window: Trying::: button2.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:48 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-2=-2
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:48 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:48 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:48 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:49 pathID:0 action:$button3.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button3" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button3 onClick null]
[INFO] Window: Dispatching $button3.onClick
[INFO] Window: Trying::: button3.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:50 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-3=-3
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:50 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:50 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:50 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:51 pathID:0 action:$button4.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button4" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button4 onClick null]
[INFO] Window: Dispatching $button4.onClick
[INFO] Window: Trying::: button4.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:52 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-4=-4
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:52 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:52 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:52 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:53 pathID:0 action:$button5.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button5" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button5 onClick null]
[INFO] Window: Dispatching $button5.onClick
[INFO] Window: Trying::: button5.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:54 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-5=-5
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:54 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:54 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:54 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:55 pathID:0 action:$button6.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button6" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button6 onClick null]
[INFO] Window: Dispatching $button6.onClick
[INFO] Window: Trying::: button6.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:56 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-6=-6
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:56 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:56 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:56 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:57 pathID:0 action:$button7.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button7" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button7 onClick null]
[INFO] Window: Dispatching $button7.onClick
[INFO] Window: Trying::: button7.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:58 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-7=-7
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:58 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:58 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:58 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:59 pathID:0 action:$button8.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button8" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button8 onClick null]
[INFO] Window: Dispatching $button8.onClick
[INFO] Window: Trying::: button8.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:60 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-8=-8
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:60 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:60 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:60 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:61 pathID:0 action:$button9.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button9" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button9 onClick null]
[INFO] Window: Dispatching $button9.onClick
[INFO] Window: Trying::: button9.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:62 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0-9=-9
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:62 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:62 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:62 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:63 pathID:0 action:$button0.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button0" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button0 onClick null]
[INFO] Window: Dispatching $button0.onClick
[INFO] Window: Trying::: button0.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:64 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*0=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:64 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:64 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:64 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:65 pathID:0 action:$button1.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button1" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button1 onClick null]
[INFO] Window: Dispatching $button1.onClick
[INFO] Window: Trying::: button1.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:66 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*1=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:66 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:66 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:66 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:67 pathID:0 action:$button2.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button2" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button2 onClick null]
[INFO] Window: Dispatching $button2.onClick
[INFO] Window: Trying::: button2.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:68 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*2=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:68 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:68 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:68 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:69 pathID:0 action:$button3.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button3" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button3 onClick null]
[INFO] Window: Dispatching $button3.onClick
[INFO] Window: Trying::: button3.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:70 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*3=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:70 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:70 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:70 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:71 pathID:0 action:$button4.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button4" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button4 onClick null]
[INFO] Window: Dispatching $button4.onClick
[INFO] Window: Trying::: button4.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:72 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*4=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:72 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:72 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:72 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:73 pathID:0 action:$button5.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button5" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button5 onClick null]
[INFO] Window: Dispatching $button5.onClick
[INFO] Window: Trying::: button5.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:74 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*5=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:74 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:74 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:74 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:75 pathID:0 action:$button6.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button6" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button6 onClick null]
[INFO] Window: Dispatching $button6.onClick
[INFO] Window: Trying::: button6.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:76 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*6=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:76 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:76 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:76 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:77 pathID:0 action:$button7.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button7" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button7 onClick null]
[INFO] Window: Dispatching $button7.onClick
[INFO] Window: Trying::: button7.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:78 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*7=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:78 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:78 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:78 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:79 pathID:0 action:$button8.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button8" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button8 onClick null]
[INFO] Window: Dispatching $button8.onClick
[INFO] Window: Trying::: button8.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:80 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*8=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:80 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:80 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:80 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:81 pathID:0 action:$button9.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button9" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button9 onClick null]
[INFO] Window: Dispatching $button9.onClick
[INFO] Window: Trying::: button9.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:82 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null
[INFO] SimpleActivity: Expression: 0*9=0
[INFO] MessageQueue: Enqueing stop Message. MSG #:8
[INFO] ActivityManager: Scheduling finish of Activity "com.example.calculator.SimpleActivity"
[INFO] MessageQueue: *************** MSG #: 8 eventID:82 pathID:01
[INFO] ActivityThread: Processing message PAUSE_ACTIVITY_FINISHING
[INFO] Activity: com.example.calculator.SimpleActivity.onPause()
[INFO] MessageQueue: *************** MSG #: 9 eventID:82 pathID:001
[INFO] ActivityThread: Processing message DESTROY_ACTIVITY
[INFO] Activity: com.example.calculator.SimpleActivity.onStop()
[INFO] Activity: com.example.calculator.SimpleActivity.onDestroy()
[INFO] MessageQueue: *************** MSG #: 10 eventID:82 pathID:0001
[INFO] JPF_MessageQueue: *************** MSG #:6 eventID:83 pathID:0 action:$button0.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$button0" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$button0 onClick null]
[INFO] Window: Dispatching $button0.onClick
[INFO] Window: Trying::: button0.null
[INFO] JPF_MessageQueue: *************** MSG #:7 eventID:84 pathID:0 action:$buttonEquals.onClick()
[INFO] JPF_MessageQueue: Processing action "onClick" on "$buttonEquals" on Window "com.example.calculator.SimpleActivity"
[INFO] WindowManager: Dispatching to currentWindow [$buttonEquals onClick null]
[INFO] Window: Dispatching $buttonEquals.onClick
[INFO] Window: Trying::: buttonEquals.null

====================================================== error 1
gov.nasa.jpf.vm.NoUncaughtExceptionsProperty
java.lang.ArithmeticException: Division undefined
	at java.math.BigDecimal.divide(BigDecimal.java:1668)
	at com.udojava.evalex.Expression$4.eval(Expression.java:490)
	at com.udojava.evalex.Expression.eval(Expression.java:852)
	at com.example.calculator.CalculatorActivity.calculate(CalculatorActivity.java:135)
	at com.example.calculator.CalculatorActivity.onClick(CalculatorActivity.java:96)
	at android.view.View.onClick(View.java:463)
	at java.lang.reflect.Method.invoke(gov.nasa.jpf.vm.JPF_java_lang_reflect_Method)
	at android.view.Window.handleViewAction(Window.java:211)
	at android.view.WindowManager.handleViewAction(WindowManager.java:52)
	at android.os.MessageQueue.getNextScriptAction(gov.nasa.jpf.android.JPF_android_os_MessageQueue)
	at android.os.MessageQueue.next(MessageQueue.java:59)
	at android.os.Looper.loop(Looper.java:88)
	at android.app.ActivityThread.main(ActivityThread.java:2199)
	at android.os.ServiceManager.start(ServiceManager.java:73)
	at com.example.calculator.SimpleActivity.main(SimpleActivity.java:0)

====================================================== error input sequence

@startIntent.setComponent("com.example.calculator.SimpleActivity")
startActivity("@startIntent")
$button0.onClick()
$buttonDiv.onClick()
$button0.onClick()
$buttonEquals.onClick()

====================================================== coverage statistics

-------------------------------------------- class coverage ------------------------------------------------
bytecode            line                basic-block         branch              methods             location
------------------------------------------------------------------------------------------------------------
0.68 (311/459)      0.56 (40/71)        0.56 (71/127)       0.00 (0/9)          0.64 (7/11)         com.example.calculator.CalculatorActivity
0.48 (15/31)        0.60 (6/10)         0.62 (8/13)          -                  0.75 (3/4)          com.example.calculator.SimpleActivity

------------------------------------------------------------------------------------------------------------
0.67 (326/490)      0.57 (46/81)        0.56 (79/140)       0.00 (0/9)          0.67 (10/15)        1.00 (2/2)         total

====================================================== results
error #1: gov.nasa.jpf.vm.NoUncaughtExceptionsProperty "java.lang.ArithmeticException: Division undefined ..."

====================================================== statistics
elapsed time:       00:00:03
states:             new=63,visited=0,backtracked=62,end=20
search:             maxDepth=5,constraints=0
choice generators:  thread=2 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=1), data=14
heap:               new=25340,released=9820,maxLive=3104,gcCycles=62
instructions:       839312
max memory:         114MB
loaded code:        classes=228,methods=4146

====================================================== search finished: 12/20/16 8:10 PM
```


