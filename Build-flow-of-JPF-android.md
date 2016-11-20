##Install Dependencies
```java
sudo yum install junit
sudo yum install hamcrest
sudo yum install git
sudo yum install mercurial
sudo yum install ant
```
### set jpf site properties
```java
$ mkdir ~/.jpf
$ vim ~/.jpf/site.properties
```
#### Modify `site.properties` as 

```java
# JPF site configuration

jpf-core=${user.home}/projects/jpf-core
jpf-nhandler=${user.home}/projects/jpf-nhandler
jpf-android=${user.home}/projects/jpf-android
extensions=${jpf-core},${jpf-nhandler},${jpf-android}
```

### jpf core

```java
projects $ curl -L -O "http://bitbucket.org/heila/jpf-android/downloads/jpf-core.tar.gz"
projects $ tar xf jpf-core.tar.gz
projects $ cd jpf-core
projects/jpf-core $ ant clean build
```
### jpf-nhandler
```java
projects $ hg clone https://bitbucket.org/nastaran/jpf-nhandler
projects $ cd jpf-nhandler
projects/jpf-nhandler $ ant clean build
```
### jpf-android
```java
projects $ git clone https://bitbucket.org/heila/jpf-android
projects $ mv jpf-android jpf-android_clone
projects $ cd jpf-android_clone
projects/jpf-android_clone $ mv jpf-android ../
projects/jpf-android $ cd ../jpf-android
projects/jpf-android $ ant clean build
```
Download Tree to see the file structure 
```java
sudo yum install tree
tree -C -L 2
```
```js
├── Applications
│   ├── Calculator
│   ├── RandomMusicPlayer
│   ├── RSSReader
│   └── Testing
├── jpf-android
│   ├── bin
│   ├── build
│   ├── build.xml
│   ├── eclipse
│   ├── jpf.properties
│   ├── lib
│   ├── src
│   └── tools
├── jpf-android_clone
│   ├── LICENSE
│   ├── Papers
│   └── README.md
├── jpf-core
│   ├── bin
│   ├── build
│   ├── build.properties
│   ├── build.xml
│   ├── eclipse
│   ├── jpf.properties
│   ├── lib
│   ├── nbproject
│   ├── NOSA-1.3-JPF
│   ├── README
│   └── src
├── jpf-core.tar.gz
└── jpf-nhandler
    ├── bin
    ├── build
    ├── build.xml
    ├── COPYING.txt
    ├── eclipse
    ├── jpf.properties
    ├── lib
    ├── nbproject
    ├── onthefly
    ├── README.md
    ├── src
    └── tools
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

