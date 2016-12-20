```java
12-20 18:39:10.689  2891  2891 E uncrypt : failed to clear bootloader message: failed to find /misc partition
12-20 18:39:10.689  1504  2680 E RecoverySystemService: uncrypt failed with status: -1
12-20 18:39:10.689  2891  2891 I uncrypt :   received 0, exiting now
12-20 18:39:10.698  2428  2889 E SystemUpdateService: Failed to call RecoverySystem.cancelScheduledUpdate
12-20 18:39:10.698  2428  2889 E SystemUpdateService: java.lang.reflect.InvocationTargetException
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at java.lang.reflect.Method.invoke(Native Method)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at uiw.c(:com.google.android.gms:134)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at abyt.d(:com.google.android.gms:190)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at abyt.o(:com.google.android.gms:2100)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at abyt.a(:com.google.android.gms:443)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at abyt.doInBackground(:com.google.android.gms:50433)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at android.os.AsyncTask$2.call(AsyncTask.java:305)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at java.util.concurrent.FutureTask.run(FutureTask.java:237)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at java.lang.Thread.run(Thread.java:761)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: Caused by: java.io.IOException: cancel scheduled update failed
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	at android.os.RecoverySystem.cancelScheduledUpdate(RecoverySystem.java:563)
12-20 18:39:10.698  2428  2889 E SystemUpdateService: 	... 9 more
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: exception trying to cancel scheduled update
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: java.io.IOException: Failed to invoke RecoverySystem.cancelScheduledUpdate
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at uiw.c(:com.google.android.gms:140)
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at abyt.d(:com.google.android.gms:190)
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at abyt.o(:com.google.android.gms:2100)
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at abyt.a(:com.google.android.gms:443)
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at abyt.doInBackground(:com.google.android.gms:50433)
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at android.os.AsyncTask$2.call(AsyncTask.java:305)
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at java.util.concurrent.FutureTask.run(FutureTask.java:237)
12-20 18:39:10.698  2428  2889 E SystemUpdateTask: 	at java.lang.Thread.run(Thread.java:761)
12-20 18:39:10.702  2038  2038 W ContentTaskController: Invalid task was provided to stopTracking.
12-20 18:39:10.703  2038  2038 E NetworkScheduler.ATC: Provided calling package not found: com.google.android.apps.photos
```