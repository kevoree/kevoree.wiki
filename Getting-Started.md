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
      <url>https://github.com/dukeboard/kevoree/raw/master/embedded-repo</url>
     </repository>
    </repositories>

Add Kevoree root component to your pom.xml file
    <parent>
        <artifactId>org.kevoree.library.root</artifactId>
        <groupId>org.kevoree.library</groupId>
        <version>2.2.1-SNAPSHOT</version>
    </parent>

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

**Step 3.** Build your newly created package
    mvn clean install

**Step 4.** Start a kevoree node on your workstation

Download latest standalone kevoree runtime jar file from
   
    https://github.com/dukeboard/kevoree/tree/master/embedded-repo/org/kevoree/platform/org.kevoree.platform.osgi.standalone/2.2.1-SNAPSHOT?raw=true

and start it
    java -jar org.kevoree.platform.osgi.standalone-2.2.1-SNAPSHOT.jar

Note: to start a node with a specific name, for example "NyNode1" you should use this command
    java -Dnode.name="NyNode1" -jar org.kevoree.platform.osgi.standalone-2.2.1-SNAPSHOT.jar

**Step 5.** Create a configuration with the graphical editor.

Download the latest jar editor from

    https://github.com/dukeboard/kevoree/tree/master/embedded-repo/org/kevoree/tools/org.kevoree.tools.ui.editor.standalone/2.2.1-SNAPSHOT?raw=true

and start it 
    java -jar org.kevoree.tools.ui.editor.standalone-2.2.1-SNAPSHOT.jar

* Click on 'Add node' to create a node in your configuration
* Click on LoadLib to load the jar file containing your newly created component. Your component appears on the left of the editor
* Drag and drop a component in the node you have created above. Click on the newly created component instance and change its 'name attribute.
* click on the node, then on 'push' to send your configuration to the node started above. Check the output of the node.

**Step 6.** Change your configuration and push it again on your node.

For example try to delete the component, create several components, etc...

