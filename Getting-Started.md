Getting Started with Kevoree

   Kevoree is a component platform, the best way to evaluate it is to play with it and define your own components. 

Let's start with your first Kevoree application: Hello World!.

## Quick start !
Here is a quick solution to deploy a first 'Hello World' component on a standalone node (on your your workstation).

** Requirement: **

  *  Apache Maven (version >= 2.2.1, installation <http://maven.apache.org/> )

**Step 1.** Create maven project (command line or with your favorite IDE)
<pre><code>
mvn archetype:create \
  -DarchetypeGroupId=org.apache.maven.archetypes \
  -DgroupId=com.mycompany \
  -DartifactId=com.mycompany.kevoreelibraryName
</code></pre>

Add Kevoree repository to your pom.xml file
    <repositories>
        <repository>
            <id>kevoree-github</id>
            <url>http://dukeboard.github.com/kevoree/maven/</url>
        </repository>
    </repositories>
    <pluginRepositories>
        <pluginRepository>
            <id>plugin.kevoree-github</id>
            <url>http://dukeboard.github.com/kevoree/maven/</url>
        </pluginRepository>
    </pluginRepositories>

Add dependencies and plugins to your pom.xml file
    <dependencies>
        <dependency>
            <groupId>org.kevoree</groupId>
            <artifactId>org.kevoree.framework</artifactId>
            <version>2.2.1-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.kevoree.tools</groupId>
            <artifactId>org.kevoree.tools.annotation.api</artifactId>
            <version>2.2.1-SNAPSHOT</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.kevoree.tools</groupId>
                <artifactId>org.kevoree.tools.annotation.mavenplugin</artifactId>
                <extensions>true</extensions>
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

**Step 2.** Create a component in your maven project

Create a java class with the following source code:
<pre><code>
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
    }
</code></pre>

**Step 3.** Install a server for Bundle provisionning

Bundles will be provisioned on your Kevoree node using maven URIs. 
Thus a repository needs to be available. 
In this tutorial we use your PC, and your local maven repository (directory <user>/.m2/repository). 

For that you need first to install a web server on your PC.

For windows user, TinyWeb (http://www.ritlabs.com/en/products/tinyweb/) can be used.

> <TinyWeb path>tiny  C:\Users\<user>\.m2\repository

For linux or mac users …. TBC

You also need to set the **kevoree.repositories** property in your maven environmment.

For instance add in your .m2/settings.xml file:

    <profiles>
        <profile>
            <id>use-kevoree</id>
            <properties>
                <kevoree.repositories>http://<you repository server address></kevoree.repositories>
            </properties>
        </profile>
    </profiles>

    <activeProfiles>
        <activeProfile>use-kevoree</activeProfile>
    </activeProfiles>

**Step 4.** Build your newly created package
    mvn clean install

**Step 5.** Start a kevoree node on your workstation

You can use the following JNLP link [[http://dukeboard.github.com/kevoree/releases/KevoreeRuntime.jnlp]].

It will start a Kevoree node with a console bound to the Felix shell.

You can also download the latest standalone kevoree runtime jar file from
   
    https://github.com/dukeboard/kevoree/tree/master/embedded-repo/org/kevoree/platform/org.kevoree.platform.osgi.standalone/2.2.1-SNAPSHOT?raw=true

and start it manually
    java -jar org.kevoree.platform.osgi.standalone-2.2.1-SNAPSHOT.jar

Note: to start a node with a specific name, for example "MyNode1" you should use this command
    java -Dnode.name="MyNode1" -jar org.kevoree.platform.osgi.standalone-2.2.1-SNAPSHOT.jar

**Step 6.** Create a configuration with the graphical editor.

Launch the configuration editor with the following JNLP link [[http://dukeboard.github.com/kevoree/releases/KevoreeEditor.jnlp]]

* Click on 'Add node' to create a node in your configuration, eventually change node name and IP address
* Click on LoadLib to load the jar file containing your newly created component. Your component appears on the left of the editor
* Drag and drop a component in the node you have created above. Click on the newly created component instance and change its 'name attribute.
* click on the node, then on 'push' to send your configuration to the node started above. Check the output of the node.

**Step 7.** Change your configuration and push it again on your node.

For example try to delete the component, create several components, etc...

