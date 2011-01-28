Getting Started with Kevoree

   Kevoree is a component platform, the best way to evaluate it is to define your own component. Let's have a look to Kevoree tools in order to realize it.

## Quick start !
A quick and dirty solution in order to do a first proof of concept.

** Requirement: **

  *  Apache Maven (version >= 2.2.1, installation <http://maven.apache.org/> )
  *  Android SDK
  *  Rooted android device

1.   Create maven project (command line or with your favorite IDE

<pre><code>
mvn archetype:create \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DgroupId=com.mycompany \
  -DartifactId=com.mycompany.kevoreelibraryName
</code></pre>

2.   Add Kevoree repository to your pom.xml file

    <repositories>
     <repository>
      <id>kevoree-github</id>
      <url>https://github.com/dukeboard/kevoree/raw/master/embedded-repo</url>
     </repository>
    </repositories>


New start a new node

Download standalone kevoree runtime jar file

    https://github.com/dukeboard/kevoree/raw/master/embedded-repo/org/kevoree/platform/org.kevoree.platform.osgi.standalone/2.2.1-SNAPSHOT/org.kevoree.platform.osgi.standalone-2.2.1-SNAPSHOT.jar

And Kevoree standalone editor

    https://github.com/dukeboard/kevoree/raw/master/embedded-repo/org/kevoree/tools/org.kevoree.tools.ui.editor.standalone/2.2.1-SNAPSHOT/org.kevoree.tools.ui.editor.standalone-2.2.1-SNAPSHOT.jar

An start it using

    java -jar org.kevoree.platform.osgi.standalone-2.2.1-SNAPSHOT.jar

And

    java -jar org.kevoree.tools.ui.editor.standalone-2.2.1-SNAPSHOT.jar




## Maven integrated

## Netbeans integrated

## Eclipse integrated