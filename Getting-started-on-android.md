**Prerequisite**

* Android SDK installed on your workstation
* An android device with a debug link (apk installation, output trace) and with a network access to you workstation for components provisioning.
* HelloWorld component as created in [[Getting Started on J2SE|Getting Started]]

**Step 1.** Build your HelloWorld component for Android : add _dex _build phase to your component pom.xml

Add the following lines in the pom.xml, and build again with mvn install.

    <properties>
        <android.home>.... your Android SDK installation directory ...</android.home>
        <android.tools.aapt>${android.home}/platform-tools/aapt</android.tools.aapt>
        <android.tools.dx>${android.home}/platform-tools/dx.bat</android.tools.dx>
    </properties>

    <build>
        <plugins>
        ...
        <!-- android dex phase -->
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>1.1</version>
                <executions>
                    <execution>
                        <id>generate-dex</id>
                        <phase>package</phase>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                        <configuration>
                            <executable>${android.tools.dx}</executable>
                            <arguments>
                                <argument>--dex</argument>
                                <argument>--core-library</argument>
                                <argument>--output=${project.build.directory}/classes.dex</argument>
                                <argument>${project.build.directory}/${project.build.finalName}.jar</argument>
                            </arguments>
                        </configuration>
                    </execution>
                    <execution>
                        <id>prepare-dexed-jar</id>
                        <phase>package</phase>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                        <configuration>
                            <executable>${android.tools.aapt}</executable>
                            <workingDirectory>${project.build.directory}</workingDirectory>
                            <arguments>
                                <argument>add</argument>
                                <argument>${project.build.directory}/${project.build.finalName}.jar</argument>
                                <argument>classes.dex</argument>
                            </arguments>
                        </configuration>
                    </execution>
                </executions>
            </plugin>		
        </plugins>
    </build>

**Step 2.** Start Kevoree runtime on Android

Get the Kevoree apk from the page [[http://dist.kevoree.org/]]. Install it on your Android device

    adb install org.kevoree.platform.osgi.android-1.0.0-xxx.apk

On your Android device, start KevoreeRuntime application.
On the Admin panel, you can change the default node name (dukeTab). 
Click Start button to actually start the Kevoree runtime.
When the Kevoree runtime sucessfully  starts, the following outputs are visible on the debug output:

    adb logcat
    ...
    I/kevoree.osgi.service.logger(12360): Kevoree Remote Port => 8000
    I/kevoree.osgi.service.logger(12360): Starting the internal [HTTP/1.1] server on port 8000
    I/kevoree.osgi.service.logger(12360): Kevoree Remote Started !
    I/art2.osgi.service.logger(12360): OSGi framework started in: 3 seconds
    ...

**Step 3.** Start a Kevoree node on your workstation for component provisioning

When components are deployed on a remote node, the Kevoree runtime tries to provision them from different sources:

1. local maven repository

2. Kevoree repository http://maven.kevoree.org/

3. Other nodes of the model

Thus you need to start a Kevoree node on your workstation, that will be used as a provisioning server with access to your local maven repository: use the JNLP link  [[http://dist.kevoree.org/KevoreeRuntime.php]].

**Step 4.** Create a model for deployement.

Your model should contains 2 nodes:

* The Android node, on which you HelloWorld component is instantiated.

* The node on your workstation, that is used as provisioning  server.

Start the Kevoree Editor [[http://dist.kevoree.org/KevoreeEditor.php]] and create the following model:

![hellomodel](https://github.com/dukeboard/kevoree/raw/master/kevoree-docs/wiki-pictures/androidHelloModel.PNG)

Edit the ip address of each node:

* click on the node

* select KEVOREE.remote.node.ip attribute

* edit the IP address

* click on ADD

**Step 5.** Deploy your model on the Android node

In the graphical editor, select the Android node, and click Push.
Check the trace on the Android debug output

    I/kevoree.osgi.service.logger(21784): Hello null
    I/o*.k*.a*.d*.o*.Kevoree*(21784): Result : true
    I/kevoree.osgi.service.logger(21784): Deploy time = 6489 ms
    I/o*.k*.c*.i*.KevoreeCor*(21784): Deploy result true
