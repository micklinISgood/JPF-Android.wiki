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
