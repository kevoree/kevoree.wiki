Getting Started with Kevoree on a J2SE environment

Kevoree is a component platform, the best way to evaluate it is to play with it and define your own components. 

Let's start with your first Kevoree application: Hello World!

## Quick start !
Here is a quick solution to deploy a first 'Hello World' component on a standalone node (on your your workstation).

Watch this on Vimeo!
You can watch us on Vimeo doing the getting started J2SE :

<object width="400" height="225"><param name="allowfullscreen" value="true" /><param name="allowscriptaccess" value="always" /><param name="movie" value="http://vimeo.com/moogaloop.swf?clip_id=30186973&amp;server=vimeo.com&amp;show_title=0&amp;show_byline=0&amp;show_portrait=0&amp;color=00adef&amp;fullscreen=1&amp;autoplay=0&amp;loop=0" /><embed src="http://vimeo.com/moogaloop.swf?clip_id=30186973&amp;server=vimeo.com&amp;show_title=0&amp;show_byline=0&amp;show_portrait=0&amp;color=00adef&amp;fullscreen=1&amp;autoplay=0&amp;loop=0" type="application/x-shockwave-flash" allowfullscreen="true" allowscriptaccess="always" width="400" height="225"></embed></object>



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

**Step 1.** Create maven project (command line or with your favorite IDE)
<pre><code>
mvn archetype:generate \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DgroupId=org.kevoree.samples \
  -DartifactId=org.kevoree.samples.libJ2SE
</code></pre>


**Step 2.** Replace your pom.xml file by the following rows   
 
	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>

	  <groupId>org.kevoree.samples</groupId>
	  <artifactId>org.kevoree.samples.libJ2SE</artifactId>
	  <version>1.0.0-SNAPSHOT</version>
	  <packaging>bundle</packaging>

		 <repositories>
		<repository>
		    <id>scala-tools.org</id>
		    <name>Scala-tools Maven2 Repository</name>
		    <url>http://scala-tools.org/repo-releases</url>
		</repository>
		<repository>
		    <id>kevoree-release</id>
		    <url>http://maven.kevoree.org/release</url>
		</repository>
		<repository>
		    <id>kevoree-snapshots</id>
		    <url>http://maven.kevoree.org/snapshots</url>
		</repository>
	    </repositories>

	    <pluginRepositories>
		<pluginRepository>
		    <id>plugin.scala-tools.org</id>
		    <name>Plugin Scala-tools Maven2 Repository</name>
		    <url>http://scala-tools.org/repo-releases</url>
		</pluginRepository>
		<pluginRepository>
		    <id>plugin.kevoree-github</id>
		    <url>http://maven.kevoree.org/release</url>
		</pluginRepository>
		<pluginRepository>
		    <id>plugin.kevoree-snapshots</id>
		    <url>http://maven.kevoree.org/snapshots</url>
		</pluginRepository>
	    </pluginRepositories>

	  <name>org.kevoree.samples.libJ2SE</name>
	  <url>http://maven.apache.org</url>

	<properties>
	     <kevoree.version>1.3.0-SNAPSHOT</kevoree.version>
	    </properties>
	   <dependencies>
	    <dependency>
		<groupId>org.kevoree</groupId>
		<artifactId>org.kevoree.framework</artifactId>
		<version>${kevoree.version}</version>
	    </dependency>
	    <dependency>
		<groupId>org.kevoree.tools</groupId>
		<artifactId>org.kevoree.tools.annotation.api</artifactId>
		<version>${kevoree.version}</version>
	    </dependency>
	</dependencies>

	<build>
	    <plugins>
		<plugin>
		    <groupId>org.kevoree.tools</groupId>
		    <artifactId>org.kevoree.tools.annotation.mavenplugin</artifactId>
		    <version>${kevoree.version}</version>
		    <extensions>true</extensions>
		    <configuration>
		        <nodeTypeNames>JavaSENode</nodeTypeNames>
		    </configuration>
		    <executions>
		        <execution>
		            <goals>
		                <goal>generate</goal>
		                <goal>compile</goal>
		            </goals>
		        </execution>
		    </executions>
		</plugin>
		 <!-- Felix BnD plugin : allow Bundle packaging : generate OSGi JAR -->
		<plugin>
		    <groupId>org.apache.felix</groupId>
		    <artifactId>maven-bundle-plugin</artifactId>
		    <version>2.3.5</version>
		    <extensions>true</extensions>
		</plugin>
		<!-- Java compiler plugin -->
		<plugin>
		    <groupId>org.apache.maven.plugins</groupId>
		    <artifactId>maven-compiler-plugin</artifactId>
		    <version>2.3.2</version>
		    <configuration>
		        <source>1.6</source>
		        <target>1.6</target>
		        <encoding>${project.build.sourceEncoding}</encoding>
		    </configuration>
		</plugin>
	    </plugins>
	</build>

	</project>


**Step 3.** Create ComponentA.java in your maven project

Create a java class with the following source code:
```java
	package org.kevoree.samples;

	import org.kevoree.annotation.*;
	import org.kevoree.framework.AbstractComponentType;
	import org.kevoree.framework.MessagePort;

	@DictionaryType({@DictionaryAttribute(name="name",defaultValue="World",optional=true)})
	@Library(name="sample")
	public class ComponentA extends AbstractComponentType implements  Runnable{


	    @Start
	    public void start() {
		System.out.println("Hello " + getDictionary().get("name"));

	    }
	  
	    @Stop
	    public void stop() {
		System.out.println("Bye");
	    }

	    @Update
	    public void update() {
		 System.out.println("Hello " + getDictionary().get("name"));
	    }

	    @Override
	    public void run() {


	    }
	}

```

**Step 4.** Remove AppTest.java in your maven project

Here's the resulting tree of the created project :

	└── org.kevoree.samples.libJ2SE
	    ├── pom.xml
	    └── src
		├── main
		│   └── java
		│       └── org
		│           └── kevoree
		│               ├── App.java
		│               └── ComponentA.java
		└── test
		    └── java
		        └── org
		            └── kevoree
		                
**Step 5.** Build your newly created package

    mvn clean install 

This command is needed to build your package but also to add it on your local maven repository.

NOTE: the directory org.kevoree.samples.libJ2SE/target have to contain the file "org.kevoree.samples.libJ2SE-1.0.0-SNAPSHOT.jar"

**Step 6.** Start a kevoree node on your workstation

*Execute the latest standalone kevoree runtime use the following JNLP link [[http://dist.kevoree.org/KevoreeRuntimeSnapshot.php]].   

* You can also start a Kevoree node with a console

    java -Dnode.name="xyz" -jar org.kevoree.platform.osgi.standalone-xxx.jar

NOTE: Security Warning : Allow the application to create a desktop launcher.

* Edit the node name, keep-it in your mind, it is used as the ID with Kevoree graphical editor to push the model.
* Select the node type : RestNode 
* Click-on the button ok 

The following screenshots replay the steps 

![kevoree runtime](https://github.com/dukeboard/kevoree/blob/1.4.0-SNAPSHOT/kevoree-docs/figures/getstarted/kevoree_runtime.png?raw=true)

![kevoree running node](https://github.com/dukeboard/kevoree/blob/1.4.0-SNAPSHOT/kevoree-docs/figures/getstarted/kevoree_runtime_running.png?raw=true)

**Step 7.** Create a model/configuration with the Kevoree graphical editor.

* Execute the lastest kevoree configuration editor use the following JNLP link  [[http://dist.kevoree.org/KevoreeEditorSnapshot.php]]

* You can also start a Kevoree editor with a console

    java -Dnode.name="xyz" -jar org.kevoree.tools.ui.editor.standalone-X.jar

NOTE: Security Warning : Allow the application to create a desktop launcher.

* Select Model->Merge Lib to load the jar file containing your newly created component "org.kevoree.samples.libJ2SE-1.0.0-SNAPSHOT.jar". Your component appears on the left of the editor

* Select Model->Merge Base Stable Lib 

![merge lib](https://github.com/dukeboard/kevoree/blob/1.4.0-SNAPSHOT/kevoree-docs/figures/getstarted/merge_lib.png?raw=true)

* Drag and drop a component in the node you have created above. Click on the newly created component instance and change its 'name attribute.

![drag drop](https://github.com/dukeboard/kevoree/blob/1.4.0-SNAPSHOT/kevoree-docs/figures/getstarted/drag_drop.png?raw=true)

* click on the node, then on 'push' to send your configuration to the node started above. Check the output of the node console.

![push](https://github.com/dukeboard/kevoree/blob/1.4.0-SNAPSHOT/kevoree-docs/figures/getstarted/push.png?raw=true)
Bundles/components are provisioned on your Kevoree node using maven URIs.
By default bundles are provisionned first from you local maven repository (associated to your user name) then from the repositories that are specified in the pom.xml of the components, and finally then from others kevoree nodes of your model configuration. Thus you needs to create node configuration for provisionning only when you want to deploy components on remote nodes.


**Step 8.** Change your configuration and push it again on your node.

For example try to delete the component, create several components, etc...

**Step 9.** Next Steps, Create ComponentB.java in your maven project

Create a java class with the following source code:
```java
	package org.kevoree.samples;

	import org.kevoree.annotation.*;
	import org.kevoree.framework.AbstractComponentType;
	import org.kevoree.framework.MessagePort;

	@DictionaryType({@DictionaryAttribute(name="name",defaultValue="Kevoree",optional=true)})
	@ComponentType
	  @Requires({
	      @RequiredPort(name = "out", type = PortType.MESSAGE,optional = true)

	  })
	@Library(name="sample")
	public class ComponentB extends AbstractComponentType implements  Runnable{


	    Thread t=null;
	    @Start
	    public void start() {
		System.out.println("Hello " + getDictionary().get("name"));
		t =new Thread(this);
		t.start();
	    }
	  
	    @Stop
	    public void stop() {
		System.out.println("Bye");
		t.stop();
	    }

	    @Update
	    public void update() {
		 System.out.println("Hello " + getDictionary().get("name"));
	    }

	    @Override
	    public void run() {
		MessagePort port =   (MessagePort)     this.getPortByName("out");
		while(true)
		 {
		    port.process("Kevoree");
		     try {
		         Thread.sleep(1000);
		     } catch (InterruptedException e) {
		         e.printStackTrace();  
		     }
		 }
	    }
	}

```


