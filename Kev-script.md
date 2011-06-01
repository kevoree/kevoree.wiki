Kev script is a scripting language that allows to modify a model, either from the kev script window of the graphical editor, or from a java source code

## Kev script commands

### Node creation

    addNode <name> : <nodeType>

### Instance creation

    addComponent <component Name>@<node name> : <component type>
    addComponent <component Name>@<node name> : <component type> {<attribute name> = "value", ...}

### Channel creation

    addChannel <channel name> : <channel type>

### Port binding

    bind <component name>.<port name>@<node name> => <channel name>

### instance removal
### channel removal
### binding removal

## Call kev script interpretor from a node
...