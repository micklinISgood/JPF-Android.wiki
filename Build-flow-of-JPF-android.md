##Install Dependencies
```java
sudo yum install junit
sudo yum install hamcrest
sudo yum install git
sudo yum install mercurial
sudo yum install ant
sudo yum install tree
sudo yum install java-1.7.0-openjdk*
logout
```

If you got JAVA8 and JAVA7 running at the same time,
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
sudo apt-get install oracle-java7-set-default

```

```java
micklin@ubuntu:/usr/lib/jvm$ tree -C -L 2
.
├── default-java -> java-1.8.0-openjdk-amd64
├── java-1.8.0-openjdk-amd64 -> java-8-openjdk-amd64
├── java-7-oracle
│   ├── bin
│   ├── COPYRIGHT
│   ├── db
│   ├── include
│   ├── jre
│   ├── lib
│   ├── LICENSE
│   ├── man
│   ├── README.html
│   ├── release
│   ├── src.zip
│   ├── THIRDPARTYLICENSEREADME-JAVAFX.txt
│   └── THIRDPARTYLICENSEREADME.txt
├── java-8-oracle
│   ├── bin
│   ├── COPYRIGHT
│   ├── db
│   ├── include
│   ├── javafx-src.zip
│   ├── jre
│   ├── lib
│   ├── LICENSE
│   ├── man
│   ├── README.html
│   ├── release
│   ├── src.zip
│   ├── THIRDPARTYLICENSEREADME-JAVAFX.txt
│   └── THIRDPARTYLICENSEREADME.txt
└── jre1.7.0_01
    ├── bin
    ├── COPYRIGHT
    ├── lib
    ├── LICENSE
    ├── man
    ├── plugin
    ├── README
    ├── release
    ├── THIRDPARTYLICENSEREADME.txt
    └── Welcome.html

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

### projects dir
```java
$ git clone https://bitbucket.org/heila/jpf-android
$ mv jpf-android/ projects
$ cd projects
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
projects $ cd jpf-android
projects/jpf-android $ ant clean build
```
Use Tree to see the file structure 
```java
projects $ tree -C -L 2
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
├── jpf-nhandler
│   ├── bin
│   ├── build
│   ├── build.xml
│   ├── COPYING.txt
│   ├── eclipse
│   ├── jpf.properties
│   ├── lib
│   ├── nbproject
│   ├── onthefly
│   ├── README.md
│   ├── src
│   └── tools
├── LICENSE
├── Papers
│   ├── paper1
│   └── paper2
└── README.md

```

### Run jpf after compiled app
```java
Calculator $ java -jar ../../jpf-core/build/RunJPF.jar +info +log src/TestCalculator_Exception.jpf
``` 
###Common errors:
```java
[INFO] BFS Search
[INFO] VMListener added: gov.nasa.jpf.report.Statistics@2ef9b8bc
[INFO] SearchListener added: gov.nasa.jpf.report.Statistics@2ef9b8bc
[INFO] VMListener added: gov.nasa.jpf.vm.JVMForwarder@35fb3008
[INFO] SearchListener added: gov.nasa.jpf.vm.JVMForwarder@35fb3008
[INFO] VMListener added: gov.nasa.jpf.jvm.InjectMainListener@7225790e
[INFO] SearchListener added: gov.nasa.jpf.jvm.InjectMainListener@7225790e
[INFO] VMListener added: gov.nasa.jpf.listener.CoverageAnalyzer@54a097cc
[INFO] SearchListener added: gov.nasa.jpf.listener.CoverageAnalyzer@54a097cc
[SEVERE] cannot load system class java.lang.reflect.AnnotatedElement
```
#### Solution
```
setjdk 1.7
```
