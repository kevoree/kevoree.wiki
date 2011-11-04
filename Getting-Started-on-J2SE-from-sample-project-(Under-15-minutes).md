Getting Started with Kevoree on a J2SE environment

Kevoree is a component platform, the best way to evaluate it is to play with it and define your own components.  Let's start with your first Kevoree application: Hello World!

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

Step 1. Create maven project base on an Archetype (command line)
<pre><code>
mvn archetype:generate -DarchetypeGroupId=org.kevoree.library.archetype.javase -DarchetypeArtifactId=org.kevoree.library.archetype.javase.helloworld -DarchetypeVersion=1.4.1-SNAPSHOT -DgroupId=org.kevoree.sample -DartifactId=org.kevoree.sample.typeid -Dversion=1.4.1-SNAPSHOT -DarchetypeRepository=http://maven.kevoree.org/snapshots -Dpackage=org.kevoree.sample.typeid
</code></pre>
The output  : 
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
<pre><code>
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
</code></pre>

**Step 5.** Build your newly created package

    mvn clean install 
This command is needed to build your package but also to add it on your local maven repository.
mvn clean install

The output  : 
<code><pre>
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building KevoreeArchetype default name 1.4.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.4.1:clean (default-clean) @ org.kevoree.sample.typeid ---
[INFO] Deleting /home/jed/Desktop/sample/org.kevoree.sample.typeid/target
[INFO] 
[INFO] --- org.kevoree.tools.annotation.mavenplugin:1.4.1-SNAPSHOT:generate (default) @ org.kevoree.sample.typeid ---
[INFO] Source directory: /home/jed/Desktop/sample/org.kevoree.sample.typeid/target/generated-sources/kevoree added
[INFO] javac option: -cp
[INFO] javac option: /home/jed/.m2/repository/org/slf4j/slf4j-jdk14/1.6.2/slf4j-jdk14-1.6.2.jar:/home/jed/.m2/repository/org/codehaus/plexus/plexus-utils/2.0.6/plexus-utils-2.0.6.jar:/home/jed/.m2/repository/org/codehaus/plexus/plexus-compiler-api/1.8.1/plexus-compiler-api-1.8.1.jar:/home/jed/.m2/repository/asm/asm/3.3.1/asm-3.3.1.jar:/home/jed/.m2/repository/asm/asm-commons/3.3.1/asm-commons-3.3.1.jar:/home/jed/.m2/repository/asm/asm-tree/3.3.1/asm-tree-3.3.1.jar:/home/jed/.m2/repository/org/scala-lang/scala-compiler/2.9.1/scala-compiler-2.9.1.jar:/home/jed/.m2/repository/org/sonatype/sisu/sisu-inject-bean/2.1.1/sisu-inject-bean-2.1.1.jar:/home/jed/.m2/repository/org/sonatype/sisu/sisu-guice/2.9.4/sisu-guice-2.9.4-no_aop.jar:/home/jed/.m2/repository/org/sonatype/aether/aether-util/1.11/aether-util-1.11.jar:/home/jed/.m2/repository/org/codehaus/plexus/plexus-interpolation/1.14/plexus-interpolation-1.14.jar:/home/jed/.m2/repository/org/codehaus/plexus/plexus-component-annotations/1.5.5/plexus-component-annotations-1.5.5.jar:/home/jed/.m2/repository/org/sonatype/plexus/plexus-sec-dispatcher/1.3/plexus-sec-dispatcher-1.3.jar:/home/jed/.m2/repository/org/sonatype/plexus/plexus-cipher/1.4/plexus-cipher-1.4.jar:/home/jed/.m2/repository/backport-util-concurrent/backport-util-concurrent/3.1/backport-util-concurrent-3.1.jar:/home/jed/.m2/repository/junit/junit/3.8.1/junit-3.8.1.jar:/home/jed/.m2/repository/org/kevoree/org.kevoree.merger/1.4.1-SNAPSHOT/org.kevoree.merger-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/kevoree/org.kevoree.model/1.4.1-SNAPSHOT/org.kevoree.model-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/kevoree/tools/org.kevoree.tools.annotation.processor/1.4.1-SNAPSHOT/org.kevoree.tools.annotation.processor-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/javax/annotation/jsr250-api/1.0/jsr250-api-1.0.jar:/home/jed/.m2/repository/org/kevoree/tools/org.kevoree.tools.annotation.generator/1.4.1-SNAPSHOT/org.kevoree.tools.annotation.generator-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/kevoree/org.kevoree.api/1.4.1-SNAPSHOT/org.kevoree.api-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/kevoree/org.kevoree.adaptation.model/1.4.1-SNAPSHOT/org.kevoree.adaptation.model-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/kevoree/tools/org.kevoree.tools.annotation.api/1.4.1-SNAPSHOT/org.kevoree.tools.annotation.api-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/kevoree/org.kevoree.basechecker/1.4.1-SNAPSHOT/org.kevoree.basechecker-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/jgrapht/jgrapht-jdk1.5/0.7.3/jgrapht-jdk1.5-0.7.3.jar:/home/jed/.m2/repository/org/kevoree/org.kevoree.framework/1.4.1-SNAPSHOT/org.kevoree.framework-1.4.1-SNAPSHOT.jar:/home/jed/.m2/repository/org/osgi/org.osgi.core/4.2.0/org.osgi.core-4.2.0.jar:/home/jed/.m2/repository/org/osgi/org.osgi.compendium/4.2.0/org.osgi.compendium-4.2.0.jar:/home/jed/.m2/repository/org/bsc/maven/maven-processor-plugin/2.0.5/maven-processor-plugin-2.0.5.jar:/home/jed/.m2/repository/org/scala-lang/scala-library/2.9.1/scala-library-2.9.1.jar:/home/jed/.m2/repository/org/slf4j/slf4j-api/1.6.1/slf4j-api-1.6.1.jar:/home/jed/Desktop/sample/org.kevoree.sample.typeid/src/main/resources:/home/jed/Desktop/sample/org.kevoree.sample.typeid/target/generated-sources/kevoree/KEV-INF:/home/jed/Desktop/sample/org.kevoree.sample.typeid/target/classes:/home/jed/.m2/repository/org/slf4j/slf4j-api/1.6.2/slf4j-api-1.6.2.jar:
[INFO] javac option: -proc:only
[INFO] javac option: -d
[INFO] javac option: /home/jed/Desktop/sample/org.kevoree.sample.typeid/target/classes
[INFO] javac option: -s
[INFO] javac option: /home/jed/Desktop/sample/org.kevoree.sample.typeid/target/generated-sources/kevoree
[INFO] diagnostic Note: Save Kevoree library
[INFO] 
[INFO] --- maven-resources-plugin:2.5:resources (default-resources) @ org.kevoree.sample.typeid ---
[debug] execute contextualize
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /home/jed/Desktop/sample/org.kevoree.sample.typeid/src/main/resources
[INFO] Copying 1 resource to KEV-INF
[INFO] 
[INFO] --- maven-compiler-plugin:2.3.2:compile (default-compile) @ org.kevoree.sample.typeid ---
[INFO] Compiling 4 source files to /home/jed/Desktop/sample/org.kevoree.sample.typeid/target/classes
[INFO] 
[INFO] --- org.kevoree.tools.annotation.mavenplugin:1.4.1-SNAPSHOT:compile (default) @ org.kevoree.sample.typeid ---
Scala compilation step begin on 6 files
Scala compilation step complete in 6896 millisecondes 
[INFO] 
[INFO] --- maven-resources-plugin:2.5:testResources (default-testResources) @ org.kevoree.sample.typeid ---
[debug] execute contextualize
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /home/jed/Desktop/sample/org.kevoree.sample.typeid/src/test/resources
[INFO] 
[INFO] --- maven-compiler-plugin:2.3.2:testCompile (default-testCompile) @ org.kevoree.sample.typeid ---
[INFO] No sources to compile
[INFO] 
[INFO] --- maven-surefire-plugin:2.10:test (default-test) @ org.kevoree.sample.typeid ---
[INFO] No tests to run.
[INFO] Surefire report directory: /home/jed/Desktop/sample/org.kevoree.sample.typeid/target/surefire-reports

-------------------------------------------------------
 T E S T S
-------------------------------------------------------

Results :

Tests run: 0, Failures: 0, Errors: 0, Skipped: 0

[INFO] 
[INFO] --- maven-bundle-plugin:2.3.5:bundle (default-bundle) @ org.kevoree.sample.typeid ---
[INFO] 
[INFO] --- maven-install-plugin:2.3.1:install (default-install) @ org.kevoree.sample.typeid ---
[INFO] Installing /home/jed/Desktop/sample/org.kevoree.sample.typeid/target/org.kevoree.sample.typeid-1.4.1-SNAPSHOT.jar to /home/jed/.m2/repository/org/kevoree/sample/org.kevoree.sample.typeid/1.4.1-SNAPSHOT/org.kevoree.sample.typeid-1.4.1-SNAPSHOT.jar
[INFO] Installing /home/jed/Desktop/sample/org.kevoree.sample.typeid/pom.xml to /home/jed/.m2/repository/org/kevoree/sample/org.kevoree.sample.typeid/1.4.1-SNAPSHOT/org.kevoree.sample.typeid-1.4.1-SNAPSHOT.pom
[INFO] 
[INFO] --- maven-bundle-plugin:2.3.5:install (default-install) @ org.kevoree.sample.typeid ---
[INFO] Installing org/kevoree/sample/org.kevoree.sample.typeid/1.4.1-SNAPSHOT/org.kevoree.sample.typeid-1.4.1-SNAPSHOT.jar
[INFO] Writing OBR metadata
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 16.391s
[INFO] Finished at: Fri Nov 04 14:55:47 CET 2011
[INFO] Final Memory: 23M/259M
[INFO] ------------------------------------------------------------------------
</code></pre>

NOTE: the directory org.kevoree.sample.typeid/target have to contain the file "org.kevoree.sample.typeid-1.4.1-SNAPSHOT.jar"

**Step 6.** Start a kevoree node on your workstation

*Execute the latest standalone kevoree runtime use the following JNLP link [[http://dist.kevoree.org/KevoreeRuntimeSnapshot.php]].   

* You can also start a Kevoree node with a console

    java -Dnode.name="xyz" -jar org.kevoree.platform.osgi.standalone-xxx.jar

NOTE: Security Warning : Allow the application to create a desktop launcher.

* Edit the node name, keep-it in your mind, it is used as the ID with Kevoree graphical editor to push the model.
* Select the node type : RestNode 
* Click-on the button ok 

The following screenshots replay the steps 

![kevoree runtime](https://github.com/dukeboard/kevoree/blob/master/kevoree-docs/figures/getstarted/kevoree_runtime.png?raw=true)

![kevoree running node](https://github.com/dukeboard/kevoree/blob/master/kevoree-docs/figures/getstarted/kevoree_runtime_running.png?raw=true)

**Step 7.** Create a model/configuration with the Kevoree graphical editor.

* Execute the lastest kevoree configuration editor use the following JNLP link  [[http://dist.kevoree.org/KevoreeEditorSnapshot.php]]

* You can also start a Kevoree editor with a console

    java -Dnode.name="xyz" -jar org.kevoree.tools.ui.editor.standalone-X.jar

NOTE: Security Warning : Allow the application to create a desktop launcher.

* Select Model->Merge Lib to load the jar file containing your newly created component "org.kevoree.sample.typeid-1.4.1-SNAPSHOT.jar". Your component appears on the left of the editor

* Select Model->Merge Base Stable Lib 

![merge lib](https://github.com/dukeboard/kevoree/blob/1.4.0-SNAPSHOT/kevoree-docs/figures/getstarted/merge_lib.png?raw=true)

* Drag and drop a component in the node you have created above. Click on the newly created component instance and change its 'name attribute.

![drag drop](https://github.com/dukeboard/kevoree/blob/master/kevoree-docs/figures/getstarted/producteur_consommateur.png?raw=true)

* click on the node, then on 'push' to send your configuration to the node started above. Check the output of the node console.

![push](https://github.com/dukeboard/kevoree/blob/master/kevoree-docs/figures/getstarted/push_prod_consommateur.png?raw=true)

Bundles/components are provisioned on your Kevoree node using maven URIs.
By default bundles are provisionned first from you local maven repository (associated to your user name) then from the repositories that are specified in the pom.xml of the components, and finally then from others kevoree nodes of your model configuration. Thus you needs to create node configuration for provisionning only when you want to deploy components on remote nodes.