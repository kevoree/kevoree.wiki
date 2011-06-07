Kev script is a scripting language that allows to modify a model, either from the kev script window of the graphical editor, or from a java source code

## Kev script commands

### Starting and ending script

The command tblock surounds  other script commands

    tblock { <script commands> }

### Node creation

    addNode <name> : <nodeType>

Node creation with a specific network address

    addNode <node name> : <nodeType>
    network <node name> {"KEVOREE.remote.node.ip"="192.168.1.105"} 

### Node removal
     removeNode <node name> 

### Component Instance creation

    addComponent <component Name>@<node name> : <component type>
    addComponent <component Name>@<node name> : <component type> {<attribute name> = "value", ...}

### Component Instance removal

    removeComponent <component Name>@<node name>

### Moving component instance from one node to another

    moveComponent <component Name>@<node name> => <node name>

### Channel creation

    addChannel <channel name> : <channel type>

### Channel removal 

    removeChannel <channel name>

### Port binding

    bind <component name>.<port name>@<node name> => <channel name>

### Binding removal

    unbind <ComponentName>.<PortName>@<NodeName> => <ChannelName>


TBC 

* updateDictionary 
* addGroup
* removeGroup
* createComponentType
* createChannelType
* addPortType
* addLibrary
* removeLibrary
* addToGroup
* removeFromGroup
* network

## Using kev script editor and interpretor from the Kevoree graphical editor

KevScript -> Open Editor

## Calling kev script interpretor from a node

The interface org.kevoree.api.service.core.script.ScriptInterpreter gives access to the script interpreter.
See below an example of use.

```java
        bundleContext = ((Bundle) this.getDictionary().get("osgi.bundle")).getBundleContext();
        ServiceReference sr bundleContext.getServiceReference(ScriptInterpreter.class.getName());
        ScriptInterpreter kevScriptInterpreter = (ScriptInterpreter) bundleContext.getService(sr);
        String script = "tblock { ... addComponent ...  }";
        kevScriptInterpreter.interpret(script);
