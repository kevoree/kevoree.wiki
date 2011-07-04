Getting Started with Kevoree on a J2SE environment

   Kevoree is a component platform, the best way to evaluate it is to play with it and define your own components. 

Let's start with your first Kevoree application: Hello World!

## Quick start !
Here is a quick solution to deploy a first 'Hello World' component on a standalone node (on your your workstation).

** Requirement: **

  *  Jave Development Kit (<http://www.oracle.com/technetwork/java/javase/downloads/index.html>)

  *  Apache Maven (version >= 2.2.1, installation <http://maven.apache.org/> )

**Step 1.** Create maven project (command line or with your favorite IDE)
<pre><code>
mvn archetype:generate \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DgroupId=com.mycompany \
  -DartifactId=com.mycompany.kevoreelibraryName
</code></pre>

Add Kevoree repository to your pom.xml file

    <repositories>
        <repository>
            <id>kevoree-release</id>
            <url>http://maven.kevoree.org/release</url>
        </repository>
    </repositories>

    <pluginRepositories>
        <pluginRepository>
            <id>kevoree-plugin-release</id>
            <url>http://maven.kevoree.org/release</url>
        </pluginRepository>
    </pluginRepositories>

Add dependencies and plugins to your pom.xml file

    <properties>
         <kevoree.version>1.1.0-RC2</kevoree.version>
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
                <version>2.1.0</version>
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

Finally, you need to replace 

    <package>jar</package> 

by 

    <package>bundle</package>


**Step 2.** Create a component in your maven project

Create a java class with the following source code:
```java
    package your.package.name;
    import org.kevoree.annotation.*;
    import org.kevoree.framework.AbstractComponentType;
    @DictionaryType({@DictionaryAttribute(name="name",defaultValue="World",optional=true)})
    @ComponentType
    public class ComponentA extends AbstractComponentType  {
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
        }
    }
```

**Step 3.** Build your newly created package

    mvn clean install 

This command is needed to build your package but also to add it on your local maven repository.

**Step 4.** Start a kevoree node on your workstation

You can use the following JNLP link [[http://dist.kevoree.org/KevoreeRuntime.php]].

It will start a Kevoree node with a console bound to the Felix shell. Choose a node name.

You can also download the latest standalone kevoree runtime jar file from
   
http://maven.kevoree.org/libs-release-local/org/kevoree/platform/org.kevoree.platform.osgi.standalone/<version>

and start it manually
    java -Dnode.name="xyz" -jar org.kevoree.platform.osgi.standalone-xxx.jar

**Step 5.** Create a model/configuration with the Kevoree graphical editor.

Launch the configuration editor with the following JNLP link [[http://dist.kevoree.org/KevoreeEditor.php]]

* Select Model->Add node to create a node in your configuration, change the node name to the one chosen previously.
* Select Model->Merge Lib to load the jar file containing your newly created component. Your component appears on the left of the editor
* Drag and drop a component in the node you have created above. Click on the newly created component instance and change its 'name attribute.
* click on the node, then on 'push' to send your configuration to the node started above. Check the output of the node console.

Bundles/components are provisioned on your Kevoree node using maven URIs.
By default bundles are provisionned first from you local maven repository (associated to your user name) then from the repositories that are specified in the pom.xml of the components, and finally then from others kevoree nodes of your model configuration. Thus you needs to create node configuration for provisionning only when you want to deploy components on remote nodes.


**Step 6.** Change your configuration and push it again on your node.

For example try to delete the component, create several components, etc...

