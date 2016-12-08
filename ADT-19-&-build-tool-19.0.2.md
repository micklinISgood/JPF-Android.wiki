
[tutorial](http://askubuntu.com/questions/318246/complete-installation-guide-for-android-sdk-adt-bundle-on-ubuntu)

###Reomove Java
It could be done like this:
Remove the link:
```java
sudo update-alternatives --remove "java" "/usr/lib/jvm/jdk[version]/bin/java"    
sudo update-alternatives --remove "javac" "/usr/lib/jvm/jdk[version]/bin/javac"    
sudo update-alternatives --remove "javaws" "/usr/lib/jvm/jdk[version]/bin/javaws"
```
Then, remove the package in the /usr/lib/jvm:
sudo rm -r /usr/lib/jvm/jdk[version]

###Install java 7 apt-get
```java
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer
```

### set Android home
```java
vim /.bashrc
export ANDROID_HOME=/path to sdk/
source /.bashrc
```
### Download Old version Android SDK
```java
wget https://dl.google.com/android/repository/android-19_r02.zip
wget http://dl.google.com/android/android-sdk_r22.6.2-linux.tgz
tar -zxvf  android-sdk_r22.6.2-linux.tgz 
```
Manual download

As not every package (especially the old ones) is listed when you do android sdk list, you can also download things manually. You can manually open the XML file that is shown when during android sdk list - https://dl.google.com/android/repository/repository-11.xml

You can find there links to various types of things to download, e.g:

* ADK
  * http://dl.google.com/android/ADT-XX.0.0.zip
* SDK Tools
  * http://dl.google.com/android/repository/tools_rXX-linux_x86.zip
  * http://dl.google.com/android/repository/tools_rXX-windows.zip
  * http://dl.google.com/android/repository/tools_rXX-macosx.zip
* Platform Tools
  * http://dl.google.com/android/repository/platform-tools_rXX-linux_x86.zip
  * http://dl.google.com/android/repository/platform-tools_rXX-windows.zip
  * http://dl.google.com/android/repository/platform-tools_rXX-macosx.zip
* Build Tools
  * http://dl.google.com/android/repository/build-tools_rXX-linux.zip
  * http://dl.google.com/android/repository/build-tools_rXX-windows.zip
  * http://dl.google.com/android/repository/build-tools_rXX-macosx.zip
* Platforms
  * http://dl.google.com/android/repository/android-XX.zip

To manually download e.g. version 19.0.1 of build tools
```java
$ cd android-sdk-linux/build-tools
$ wget http://dl.google.com/android/repository/build-tools_r19.0.1-linux.zip
$ unzip build-tools_r19.0.1-linux.zip
$ mv android-4.4.2 19.0.1
$ rm build-tools_r19.0.1-linux.zip
```
Side note (ubuntu):

If you're running debian/ubuntu 64-bit, to run aapt you will need to install additional packages:
```java
sudo apt-get install lib32stdc++6
sudo apt-get install lib32z1
```

