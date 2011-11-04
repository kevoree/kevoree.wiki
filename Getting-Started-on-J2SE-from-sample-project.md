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
mvn archetype:generate -DarchetypeGroupId=org.kevoree.library.archetype.javase
-DarchetypeArtifactId=org.kevoree.library.archetype.javase.helloworld
-DarchetypeVersion=1.4.1-SNAPSHOT 
-DgroupId=org.kevoree.sample 
-DartifactId=org.kevoree.sample.typeid -Dversion=1.4.1-SNAPSHOT -DarchetypeRepository=http://maven.kevoree.org/snapshots 
-Dpackage=org.kevoree.sample.typeid
</code></pre>