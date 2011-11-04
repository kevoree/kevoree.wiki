etting Started with Kevoree on a J2SE environment

Kevoree is a component platform, the best way to evaluate it is to play with it and define your own components. 

Let's start with your first Kevoree application: Hello World!

## Quick start !
Here is a quick solution to deploy a first 'Hello World' component on a standalone node (on your your workstation).

Watch this on Vimeo!
You can watch us on Vimeo doing the getting started J2SE :
[http://vimeo.com/30186973](http://vimeo.com/30186973)


**Prerequisites third party **

<table border="1">
<tbody>
<tr>
<th align="center"><strong>Name</strong></span></th>
<th align="center"><strong>Where</strong></span></th>
</tr>
<tr><td >Java (version 1.6.x) </td><td ><a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">http://www.oracle.com/technetwork/java/javase/downloads/index.html</a></td></tr>
<tr><td > Apache Maven (version >= 2.2.1) </td><td ><a href="http://maven.apache.org/download.html">http://maven.apache.org/download.html</a></td></tr>
<tr><td >Runtime JavaSE </td><td ><a href="http://dist.kevoree.org/KevoreeRuntimeStable.php">Kevoree Runtime (Stable version)</a></td></tr>
<tr><td >Kevoree Editor </td><td ><a href="http://dist.kevoree.org/KevoreeEditorStable.php">Kevoree Editor (Stable version)</a></td></tr>

</tbody>
</table>

To check that you have installed the items correctly, you can run a "-version" command on each of these:
<pre><code>
java -version
java version "1.6.0_22"
OpenJDK Runtime Environment (IcedTea6 1.10.2) (6b22-1.10.2-0ubuntu1~11.04.1)
OpenJDK 64-Bit Server VM (build 20.0-b11, mixed mode)
</code></pre>
<pre><code>
mvn -version
Apache Maven 2.2.1 (rdebian-4)
Java version: 1.6.0_22
Java home: /usr/lib/jvm/java-6-openjdk/jre
Default locale: fr_FR, platform encoding: UTF-8
OS name: "linux" version: "2.6.38-11-generic" arch: "amd64" Family: "unix"
</code></pre>

Step 1. Create maven project (command line or with your favorite IDE)
<pre><code>
mvn archetype:generate -DarchetypeGroupId=org.kevoree.library.archetype.javase -DarchetypeArtifactId=org.kevoree.library.archetype.javase.helloworld -DarchetypeVersion=1.4.1-SNAPSHOT -DgroupId=org.kevoree.sample -DartifactId=org.kevoree.sample.typeid -Dversion=1.4.1-SNAPSHOT -DarchetypeRepository=http://maven.kevoree.org/snapshots -Dpackage=org.kevoree.sample.typeid
</code></pre>

The result of the command : 
<pre><code>
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building Maven Stub Project (No POM) 1
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO]  maven-archetype-plugin:2.1:generate (default-cli) @ standalone-pom 
[INFO] 
[INFO] maven-archetype-plugin:2.1:generate (default-cli) @ standalone-pom 
[INFO] 
[INFO] --- maven-archetype-plugin:2.1:generate (default-cli) @ standalone-pom ---
[INFO] Generating project in Interactive mode
[INFO] Archetype defined by properties
Downloading: http://maven.kevoree.org/snapshots/org/kevoree/library/archetype/javase/org.kevoree.library.archetype.javase.helloworld/1.4.1-SNAPSHOT/maven-metadata.xml
Downloaded: http://maven.kevoree.org/snapshots/org/kevoree/library/archetype/javase/org.kevoree.library.archetype.javase.helloworld/1.4.1-SNAPSHOT/maven-metadata.xml (420 B at 0.5 KB/sec)
Downloading: http://maven.kevoree.org/snapshots/org/kevoree/library/archetype/javase/org.kevoree.library.archetype.javase.helloworld/1.4.1-SNAPSHOT/maven-metadata.xml
Downloaded: http://maven.kevoree.org/snapshots/org/kevoree/library/archetype/javase/org.kevoree.library.archetype.javase.helloworld/1.4.1-SNAPSHOT/maven-metadata.xml (420 B at 19.5 KB/sec)
[INFO] Using property: groupId = org.kevoree.sample
[INFO] Using property: artifactId = org.kevoree.sample.typeid
[INFO] Using property: version = 1.4.1-SNAPSHOT
[INFO] Using property: package = org.kevoree.sample.typeid
Confirm properties configuration:
groupId: org.kevoree.sample
artifactId: org.kevoree.sample.typeid
version: 1.4.1-SNAPSHOT
package: org.kevoree.sample.typeid
 Y: :  Y
[INFO] ----------------------------------------------------------------------------
[INFO] Using following parameters for creating project from Archetype: org.kevoree.library.archetype.javase.helloworld:1.4.1-SNAPSHOT
[INFO] ----------------------------------------------------------------------------
[INFO] Parameter: groupId, Value: org.kevoree.sample
[INFO] Parameter: artifactId, Value: org.kevoree.sample.typeid
[INFO] Parameter: version, Value: 1.4.1-SNAPSHOT
[INFO] Parameter: package, Value: org.kevoree.sample.typeid
[INFO] Parameter: packageInPathFormat, Value: org/kevoree/sample/typeid
[INFO] Parameter: package, Value: org.kevoree.sample.typeid
[INFO] Parameter: version, Value: 1.4.1-SNAPSHOT
[INFO] Parameter: groupId, Value: org.kevoree.sample
[INFO] Parameter: artifactId, Value: org.kevoree.sample.typeid
[INFO] project created from Archetype in dir: /home/jed/sample/org.kevoree.sample.typeid
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 3.907s
[INFO] Finished at: Fri Nov 04 11:34:19 CET 2011
[INFO] Final Memory: 8M/74M
[INFO] ------------------------------------------------------------------------
</code></pre>

Here's the resulting tree of the created project :
jed@jed:~/sample$ tree
└── org.kevoree.sample.typeid
    ├── pom.xml
    └── src
        └── main
            └── java
                └── org
                    └── kevoree
                        └── library
                            └── javase
                                └── helloworld
                                    └── org
                                        └── kevoree
                                            └── sample
                                                └── typeid
                                                    ├── HelloConsumerComponent.java
                                                    ├── HelloProducerComponent.java
                                                    ├── HelloProducerThread.java
                                                    └── HelloProductionListener.java

13 directories, 5 files
