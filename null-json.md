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