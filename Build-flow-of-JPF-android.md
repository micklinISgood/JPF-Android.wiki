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

### Download Android SDK
```java
wget https://dl-ssl.google.com/android/repository/android-19_r02.zip
```
