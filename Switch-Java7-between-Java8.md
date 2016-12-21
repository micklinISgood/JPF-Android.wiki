Edit your ~/.bash_profile and add the following:
```java
function setjdk() {  
  if [ $# -ne 0 ]; then  
   removeFromPath '/System/Library/Frameworks/JavaVM.framework/Home/bin'  
   if [ -n "${JAVA_HOME+x}" ]; then  
    removeFromPath $JAVA_HOME  
   fi  
   export JAVA_HOME=`/usr/libexec/java_home -v $@`  
   export PATH=$JAVA_HOME/bin:$PATH  
  fi  
  echo JAVA_HOME set to $JAVA_HOME  
  java -version  
 }  
 function removeFromPath() {  
  export PATH=$(echo $PATH | sed -E -e "s;:$1;;" -e "s;$1:?;;")  
 }
```
(add above function to your .bash_profile)

####Usage:
```java
$ setjdk 1.7
sudo apt-get install oracle-java7-installer
```

http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html
```java
sudo update-alternatives --config java
```
```java
There are 2 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                     Priority   Status
------------------------------------------------------------
* 0            /usr/lib/jvm/java-8-oracle/jre/bin/java   1081      auto mode
  1            /usr/lib/jvm/java-7-oracle/jre/bin/java   1         manual mode
  2            /usr/lib/jvm/java-8-oracle/jre/bin/java   1081      manual mode


```
