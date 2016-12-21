# Gradle tutorial
[![Gradle](https://img.youtube.com/vi/0bhbQdZLpIE/0.jpg)](https://www.youtube.com/watch?v=0bhbQdZLpIE)

To download and install JUnit you currently have the following options.


##JUnit 4.11 & Hamcrest 1.3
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

##Make file undeletable
How to do it?

Create the file:
```
$ touch deletemeifyoucan:D
```
Protect it:
```
$ sudo chattr +i deletemeifyoucan\:D 
[sudo] password for braiam: 
```
Try to remove it
```
$ rm deletemeifyoucan\:D 
rm: remove write-protected regular empty file ‘deletemeifyoucan:D’? y
rm: cannot remove ‘deletemeifyoucan:D’: Operation not permitted
```
Now try with root:
```
$ sudo rm deletemeifyoucan\:D 
rm: cannot remove ‘deletemeifyoucan:D’: Operation not permitted
```
Unprotect it:
```
$ sudo chattr -i deletemeifyoucan\:D 
```