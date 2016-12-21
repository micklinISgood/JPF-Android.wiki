Welcome to the JPF-Android wiki!

```java
aws ec2 stop-instances --instance-ids i-b41e8520
aws ec2 start-instances --instance-ids i-b41e8520
```

[Download java 7u1](http://www.oracle.com/technetwork/java/javase/archive-139210.html)

```java
You can do this with sudo update-alternatives :

# Adding a new alternative for "java".
sudo update-alternatives --install /usr/bin/java java /media/mydisk/jdk/bin/java 1

# remove 
sudo update-alternatives --remove java /usr/lib/jvm/jdk1.7.0_01/bin/java 

# Setting the new alternative as default for "java".
sudo update-alternatives --config java

```
```java
micklin@ubuntu:/usr/lib/jvm$ sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.7.0_01/jre/bin/java 1
micklin@ubuntu:/usr/lib/jvm$ sudo update-alternatives --config java
There are 3 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                     Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-8-oracle/jre/bin/java   1081      auto mode
* 1            /usr/lib/jvm/java-7-oracle/jre/bin/java   1         manual mode
  2            /usr/lib/jvm/java-8-oracle/jre/bin/java   1081      manual mode
  3            /usr/lib/jvm/jdk1.7.0_01/bin/java         1         manual mode

Press <enter> to keep the current choice[*], or type selection number: 3
update-alternatives: using /usr/lib/jvm/jdk1.7.0_01/bin/java to provide /usr/bin/java (java) in manual mode

```

