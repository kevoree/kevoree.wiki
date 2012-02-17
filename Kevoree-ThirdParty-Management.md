Kevoree third party libraries are extracted from Maven Project description

Using Kevoree maven plugin , one can use severals ways to add a dependency as third party (understand as present jar at runtime)

# Tag your maven dependency as type "bundle" using OSGi Bundle Plugin
# tag your maven dependency as scope "provided"
# Use a maven property to describe which dependencies need to be included or excluded.

    notation : groupID[*]:artefactID[*],groupID2[*]:artefactID2[*],groupID3[*]:artefactID3[*]...

     <properties>
        <kevoree.include>*:*</kevoree.include> <!-- include every thing -->
        <kevoree.include>org.kevoree.extra:*</kevoree.include> <!-- include every groupID extra -->
        <kevoree.exclude>org.kevoree.extra:org.kevoree.extra.vlcj</kevoree.exclude> <!-- exclude vlcj -->
    </properties>

