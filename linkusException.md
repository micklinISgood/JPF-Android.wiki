```java
java -jar ../../jpf-core/build/RunJPF.jar +info +log src/TestException.jpf
```
null location
```java
12-20 18:46:05.906  2049  2049 W ContentTaskController: Invalid task was provided to stopTracking.
12-20 18:46:05.922  2049  2049 E NetworkScheduler.ATC: Provided calling package not found: com.google.android.apps.photos
12-20 18:46:06.010  2049  2049 W ContentTaskController: Invalid task was provided to stopTracking.
12-20 18:46:06.136  2049  2049 I Auth    : [AuthDelegateWrapper] Service intent: Intent { cmp=com.google.android.gms/.auth.account.authenticator.DefaultAuthDelegateService }.
12-20 18:46:06.160  2049  2049 W GLSUser : [DeviceKeyStore] Cannot load key: Device key file not found.
12-20 18:46:06.201  1259  1285 I WVCdm   : CdmEngine::OpenSession
12-20 18:46:06.201  1259  1285 I WVCdm   : Level3 Library 4464 Sep 10 2016 21:49:53
12-20 18:46:06.203  1259  1285 W WVCdm   : Could not load liboemcrypto.so. Falling back to L3.  dlopen failed: library "liboemcrypto.so" not found
12-20 18:46:06.208  1259  1285 I WVCdm   : CdmEngine::QueryKeyControlInfo
12-20 18:46:06.208  1259  2702 I WVCdm   : CdmEngine::GenerateKeyRequest
12-20 18:46:06.209  1259  2702 D WVCdm   : PrepareKeyRequest: nonce=1200504156
12-20 18:46:06.315  1259  2857 I WVCdm   : CdmEngine::CloseSession
12-20 18:46:06.420  2681  2681 W Binder:2667_3: type=1400 audit(0.0:13): avc: denied { read } for name="/" dev="tmpfs" ino=3988 scontext=u:r:priv_app:s0:c512,c768 tcontext=u:object_r:device:s0 tclass=dir permissive=0
12-20 18:46:06.510  2667  2681 D         : HostConnection::get() New Host Connection established 0x8c36b380, tid 2681
12-20 18:46:06.705  2049  2699 W Conscrypt: Could not set socket write timeout: null
12-20 18:46:06.710  2049  2699 W Conscrypt: Could not set socket write timeout: null
12-20 18:46:06.755  2049  2699 W GLSUser : [AppCertManager] IOException while requesting key: 
12-20 18:46:06.755  2049  2699 W GLSUser : java.io.IOException: Invalid device key response.
12-20 18:46:06.755  2049  2699 W GLSUser : 	at eka.a(:com.google.android.gms:271)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at eka.a(:com.google.android.gms:4236)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at ejz.a(:com.google.android.gms:46)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at ejt.a(:com.google.android.gms:53)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at ejs.a(:com.google.android.gms:111)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at com.google.android.gms.auth.account.be.legacy.AuthCronChimeraService.b(:com.google.android.gms:4052)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at dup.call(:com.google.android.gms:2043)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at java.util.concurrent.FutureTask.run(FutureTask.java:237)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at kmo.run(:com.google.android.gms:450)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1133)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:607)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at kqt.run(:com.google.android.gms:17)
12-20 18:46:06.755  2049  2699 W GLSUser : 	at java.lang.Thread.run(Thread.java:761)
12-20 18:46:06.777  2049  2049 W ContentTaskController: Invalid newTask was provided to startTracking.
12-20 18:46:07.510  1739  2357 I OmtpVvmCarrierCfgHlpr: OmtpEvent:CONFIG_STATUS_SMS_TIME_OUT
12-20 18:46:07.511  1739  1739 I RetryPolicy: discarding deferred status: configuration_state=4
12-20 18:46:07.516  1739  1739 D VvmTaskScheduler: No more tasks, stopping service if no task are added in 5000 millis
12-20 18:46:07.517  1739  1739 D VvmTaskScheduler: create task:com.android.phone.vvm.omtp.ActivationTask
```

Incorrect json
```java
12-20 18:41:30.822  2761  3023 W response: {
12-20 18:41:30.822  2761  3023 W System.err: org.json.JSONException: End of input at character 1 of {
12-20 18:41:30.822  2761  3023 W System.err: 	at org.json.JSONTokener.syntaxError(JSONTokener.java:449)
12-20 18:41:30.823  2761  3023 W System.err: 	at org.json.JSONTokener.nextValue(JSONTokener.java:97)
12-20 18:41:30.823  2761  3023 W System.err: 	at org.json.JSONTokener.readObject(JSONTokener.java:361)
12-20 18:41:30.823  2761  3023 W System.err: 	at org.json.JSONTokener.nextValue(JSONTokener.java:100)
12-20 18:41:30.823  2761  3023 W System.err: 	at org.json.JSONObject.<init>(JSONObject.java:156)
12-20 18:41:30.823  2761  3023 W System.err: 	at org.json.JSONObject.<init>(JSONObject.java:173)
12-20 18:41:30.823  2761  3023 W System.err: 	at com.example.linkusv1.UploadlocThread.POST(UploadlocThread.java:127)
12-20 18:41:30.823  2761  3023 W System.err: 	at com.example.linkusv1.UploadlocThread.doInBackground(UploadlocThread.java:50)
12-20 18:41:30.823  2761  3023 W System.err: 	at com.example.linkusv1.UploadlocThread.doInBackground(UploadlocThread.java:1)
12-20 18:41:30.823  2761  3023 W System.err: 	at android.os.AsyncTask$2.call(AsyncTask.java:305)
12-20 18:41:30.823  2761  3023 W System.err: 	at java.util.concurrent.FutureTask.run(FutureTask.java:237)
12-20 18:41:30.823  2761  3023 W System.err: 	at android.os.AsyncTask$SerialExecutor$1.run(AsyncTask.java:243)
12-20 18:41:30.823  2761  3023 W System.err: 	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1133)
12-20 18:41:30.823  2761  3023 W System.err: 	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:607)
12-20 18:41:30.823  2761  3023 W System.err: 	at java.lang.Thread.run(Thread.java:761)

```