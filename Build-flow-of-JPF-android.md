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