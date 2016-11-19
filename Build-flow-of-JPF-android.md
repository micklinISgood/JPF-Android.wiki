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



```java
jpf-core $ ant clean build
```

```java
jpf-nhandler $ ant clean build
```

```java
jpf-android $ ant clean build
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