
-nhandler		
-```sql		
-<jar whenmanifestonly="skip">		
-```		
-When there is no file to archive, ant will skip		
-		
-RSSReader		
-```java		
-cd Applications/RSSReader		
-java -jar ../../jpf-core/build/RunJPF.jar +info +log src/TestRSS.jpf >> log		
-```		
-jpf not start yet		
-cat log		
-```		
 [INFO] not a valid source root: /Users/micklin/Documents/jpf-android/jpf-android/src/examples		 [INFO] not a valid source root: /Users/micklin/Documents/jpf-android/jpf-android/src/examples
 [INFO] watching for autoload annotation @gov.nasa.jpf.Const		 [INFO] watching for autoload annotation @gov.nasa.jpf.Const
 [INFO] watching for autoload annotation @gov.nasa.jpf.NonNull		 [INFO] watching for autoload annotation @gov.nasa.jpf.NonNull
 [WARNING] unknown classpath element: /Users/micklin/Documents/jpf-android/jpf-android/build/examples		 [WARNING] unknown classpath element: /Users/micklin/Documents/jpf-android/jpf-android/build/examples
 [WARNING] unknown classpath element: /Users/micklin/Documents/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar		 [WARNING] unknown classpath element: /Users/micklin/Documents/jpf-android/jpf-nhandler/build/jpf-nhandler-classes.jar
-[INFO] collected system classpath: /Users/micklin/Documents/jpf-android/jpf-android/../Applications/RSSReader/bin/classes:/Users/micklin/Documents/jpf-android/jpf-android/build/jpf-android-classes.jar:/Users/micklin/Documents/jpf-android/jpf-android/lib/android.jar:/Users/micklin/Documents/jpf-android/jpf-nhandler/build/examples:/Users/micklin/Documents/jpf-android/jpf-core/build/jpf-classes.jar:/Users/micklin/Documents/jpf-android/jpf-core/build/examples:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/resources.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/rt.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/jsse.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/jce.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/charsets.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/jfr.jar		+[INFO] collected system classpath: /Users/micklin/Documents/jpf-android/jpf-android/../Applications/Calculator/bin/classes:/Users/micklin/Documents/jpf-android/jpf-android/../Applications/Calculator/libs/EvalEx-1.0.jar:/Users/micklin/Documents/jpf-android/jpf-android/build/jpf-android-classes.jar:/Users/micklin/Documents/jpf-android/jpf-android/lib/android.jar:/Users/micklin/Documents/jpf-android/jpf-nhandler/build/examples:/Users/micklin/Documents/jpf-android/jpf-core/build/jpf-classes.jar:/Users/micklin/Documents/jpf-android/jpf-core/build/examples:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/resources.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/rt.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/jsse.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/jce.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/charsets.jar:/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home/jre/lib/jfr.jar
-[INFO] VMListener added: gov.nasa.jpf.report.Statistics@361de2b1		+[INFO] BFS Search
-[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@361de2b1		+[INFO] VMListener added: gov.nasa.jpf.report.Statistics@72745862
-[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@4f6f76a8		+[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@72745862
-[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@4f6f76a8		+[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@6d649643
-[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@1ed73856		+[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@6d649643
-[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@1ed73856		+[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@66c540d0
-[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@43b3a5eb		+[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@66c540d0
-[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@43b3a5eb		+[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@20224c66
-[INFO] main() method injected into class: za.android.vdm.rssreader.TimelineActivity		+[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@20224c66
-[INFO] added class candidate: za.android.vdm.rssreader.TimelineActivity		+[INFO] added class candidate: com.example.calculator.CalculatorActivity
-[INFO] used class: za.android.vdm.rssreader.TimelineActivity		+[INFO] used class: com.example.calculator.CalculatorActivity
+[INFO] add method: <init>()V
+[INFO] add method: setupGUI()V
+[INFO] add method: restoreState()V
+[INFO] add method: onClick(Landroid/view/View;)V
+[INFO] add method: clearDisplay()V
+[INFO] add method: calculate(Ljava/lang/String;)V
+[INFO] add method: updateDisplay(Ljava/lang/String;Ljava/lang/String;)V
+[INFO] add method: showError(Ljava/lang/Exception;)V
+[INFO] add method: startNextActivity()V
+[INFO] add method: expressionButtonPressed(Ljava/lang/String;)V
+[INFO] add method: getState()Landroid/os/Bundle;
+[INFO] main() method injected into class: com.example.calculator.SimpleActivity
+[INFO] added class candidate: com.example.calculator.SimpleActivity
+[INFO] used class: com.example.calculator.SimpleActivity
 [INFO] add method: <init>()V		 [INFO] add method: <init>()V
 [INFO] add method: onCreate(Landroid/os/Bundle;)V		 [INFO] add method: onCreate(Landroid/os/Bundle;)V
-[INFO] add method: onStart()V		+[INFO] add method: startNextActivity()V
-[INFO] add method: onResume()V		
-[INFO] add method: onPause()V		
-[INFO] add method: onStop()V		
-[INFO] add method: stopUpdatingService()V		
-[INFO] add method: onDestroy()V		
-[INFO] add method: updateListView(Landroid/database/Cursor;)V		
-[INFO] add method: loadRSSItemsFromDB()Landroid/database/Cursor;		
 [INFO] add method: main([Ljava/lang/String;)V		 [INFO] add method: main([Ljava/lang/String;)V
 JavaPathfinder v7.0 (rev 1188+) - (C) RIACS/NASA Ames Research Center		 JavaPathfinder v7.0 (rev 1188+) - (C) RIACS/NASA Ames Research Center
 		 
 		 
 ====================================================== system under test		 ====================================================== system under test
-za.android.vdm.rssreader.TimelineActivity.main()		+com.example.calculator.SimpleActivity.main()
 		 
-====================================================== search started: 12/8/16 9:28 PM		+====================================================== search started: 12/21/16 8:22 AM
 [INFO] ServiceManager: Starting up the Android ServiceManager...0		 [INFO] ServiceManager: Starting up the Android ServiceManager...0
-Project path: /Users/micklin/Documents/jpf-android/jpf-android/../Applications/RSSReader		+Project path: /Users/micklin/Documents/jpf-android/jpf-android/../Applications/Calculator
 Detected ANT Project		 Detected ANT Project
 [INFO] AndroidManifestParser: Manifest parsed successfully		 [INFO] AndroidManifestParser: Manifest parsed successfully
 [INFO] PackageManager: Ready!		 [INFO] PackageManager: Ready!
 @@ -72,60 +65,31 @@ java.lang.NullPointerException: array length of null object
 	at com.android.server.BatteryService.<init>(BatteryService.java:74)		 	at com.android.server.BatteryService.<init>(BatteryService.java:74)
 	at android.os.ServiceManager.<init>(ServiceManager.java:68)		 	at android.os.ServiceManager.<init>(ServiceManager.java:68)
 	at android.os.ServiceManager.start(ServiceManager.java:72)		 	at android.os.ServiceManager.start(ServiceManager.java:72)
-	at za.android.vdm.rssreader.TimelineActivity.main(TimelineActivity.java:0)		+	at com.example.calculator.SimpleActivity.main(SimpleActivity.java:0)
-		
-		
-====================================================== snapshot #1		
-thread java.lang.Thread:{id:0,name:main,status:RUNNING,priority:5,isDaemon:false,lockCount:0,suspendCount:0}		
-  owned locks:com.android.server.am.ActivityManagerService@407		
-  call stack:		
-	at java.util.ArrayList.ensureExplicitCapacity(ArrayList.java:215)		
-	at java.util.ArrayList.ensureCapacityInternal(ArrayList.java:208)		
-	at java.util.ArrayList.add(ArrayList.java:440)		
-	at com.android.server.am.ActivityManagerService.performBroadcastIntent(ActivityManagerService.java:1023)		
-	at android.app.IActivityManager.broadcastIntent(IActivityManager.java:127)		
-	at android.app.ContextImpl.sendStickyBroadcast(ContextImpl.java:558)		
-	at com.android.server.BatteryService.sendIntent(BatteryService.java:160)		
-	at com.android.server.BatteryService.<init>(BatteryService.java:74)		
-	at android.os.ServiceManager.<init>(ServiceManager.java:68)		
-	at android.os.ServiceManager.start(ServiceManager.java:72)		
-	at za.android.vdm.rssreader.TimelineActivity.main(TimelineActivity.java:0)		
 		 
 		 
 ====================================================== coverage statistics		 ====================================================== coverage statistics
 		 
 -------------------------------------------- class coverage ------------------------------------------------		 -------------------------------------------- class coverage ------------------------------------------------
 bytecode            line                basic-block         branch              methods             location		 bytecode            line                basic-block         branch              methods             location
 ------------------------------------------------------------------------------------------------------------		 ------------------------------------------------------------------------------------------------------------
-0.01 (1/170)        0.00 (0/47)         0.02 (1/55)         0.00 (0/2)          0.09 (1/11)         za.android.vdm.rssreader.TimelineActivity		+0.00 (0/455)        0.00 (0/85)         0.00 (0/124)        0.00 (0/9)          0.00 (0/11)         com.example.calculator.CalculatorActivity
-  0.00 (0/6)          0.00 (0/2)          0.00 (0/2)           -                   -                  <init>()		+0.03 (1/31)         0.00 (0/11)         0.08 (1/13)          -                  0.25 (1/4)          com.example.calculator.SimpleActivity
-  0.00 (0/21)         0.00 (0/4)          0.00 (0/9)           -                   -                  loadRSSItemsFromDB()		
-  0.00 (0/11)         0.00 (0/4)          0.00 (0/4)           -                   -                  onCreate(Bundle)		
-  0.00 (0/7)          0.00 (0/3)          0.00 (0/3)           -                   -                  onDestroy()		
-  0.00 (0/7)          0.00 (0/3)          0.00 (0/3)           -                   -                  onPause()		
-  0.00 (0/7)          0.00 (0/3)          0.00 (0/3)           -                   -                  onResume()		
-  0.00 (0/53)         0.00 (0/10)         0.00 (0/12)          -                   -                  onStart()		
-  0.00 (0/13)         0.00 (0/5)          0.00 (0/5)           -                   -                  onStop()		
-  0.00 (0/9)          0.00 (0/3)          0.00 (0/3)           -                   -                  stopUpdatingService()		
-  0.00 (0/34)         0.00 (0/10)         0.00 (0/10)         0.00 (0/2)           -                  updateListView(Cursor)		
-  0.50 (1/2)           -                  1.00 (1/1)           -                   -                  main(String[])		
 		 
 ------------------------------------------------------------------------------------------------------------		 ------------------------------------------------------------------------------------------------------------
-0.01 (1/170)        0.00 (0/47)         0.02 (1/55)         0.00 (0/2)          0.09 (1/11)         1.00 (1/1)         total		+0.00 (1/486)        0.00 (0/96)         0.01 (1/137)        0.00 (0/9)          0.07 (1/15)         1.00 (2/2)         total
 		 
 ====================================================== results		 ====================================================== results
 error #1: gov.nasa.jpf.vm.NoUncaughtExceptionsProperty "java.lang.NullPointerException: array length of nu..."		 error #1: gov.nasa.jpf.vm.NoUncaughtExceptionsProperty "java.lang.NullPointerException: array length of nu..."
 		 
 ====================================================== statistics		 ====================================================== statistics
-elapsed time:       00:00:01		+elapsed time:       00:00:00
 states:             new=1,visited=0,backtracked=0,end=0		 states:             new=1,visited=0,backtracked=0,end=0
 search:             maxDepth=1,constraints=0		 search:             maxDepth=1,constraints=0
 choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0		 choice generators:  thread=1 (signal=0,lock=1,sharedRef=0,threadApi=0,reschedule=0), data=0
-heap:               new=2112,released=0,maxLive=0,gcCycles=0		+heap:               new=2083,released=0,maxLive=0,gcCycles=0
 instructions:       23585		 instructions:       23585
 max memory:         123MB		 max memory:         123MB
-loaded code:        classes=136,methods=2936		+loaded code:        classes=138,methods=2941
-		
-====================================================== search finished: 12/8/16 9:28 PM		
 		 
-```