# Gradle tutorial
[![Gradle](https://img.youtube.com/vi/0bhbQdZLpIE/0.jpg)](https://www.youtube.com/watch?v=0bhbQdZLpIE)

To download and install JUnit you currently have the following options.

###Plain-old JAR

Download the following JARs put them on your test classpath:
```
junit.jar
hamcrest-core.jar

```
###Maven

Add a dependency to junit:junit in test scope. (Note: 4.12 is the latest stable version as of the latest edit on this page.)
```HTML
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.12</version>
  <scope>test</scope>
</dependency>
```
Gradle

See Use-with-Gradle