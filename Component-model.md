## Node

A node is an abstraction of a runtime container. Typically it is a computer, an android device...
Nodes communicates with each others through a node network


## Component
A component is a closed entity, part of a system, that has responsibility. In practice it is similar to an object class. That means type relationships such as inheritance or composition are possible between components.

Note: A model is extracted from the code thanks to Java annotations. 
All Kevoree annotations are described in the page [[Annotations|Annotations]].
The examples shown below use these annotations.

Example :
```java
    @ComponentType
    public class CompExample extends AbstractComponentType{
        @Start
        public void start() {
        ...
        }

        @Stop
        public void stop() {
        ...
        }
    }
```
### Component features

#### Dictionary
A component definition can contain parameters that are grouped in a dictionary. These parameters allows a first level of configuration. They can be optionally typed (really ?), they can be optional or mandatory, and they can be dynamically changed.

Example :
```java
    @DictionaryType({
        @DictionaryAttribute(name = "increment", defaultValue="1", optional=true)
    @DictionaryAttribute(name = "initialValue")
    })
    @ComponentType
    public class Counter extends AbstractComponentType{
    ...
    }
```
#### Port
By default, several types of port exist:

- message port: asynchronous
- service port: synchronous

A component can have required ports (or input ports) and provided ports (or output ports).

Example:
```java
    @Requires({
        @RequiredPort(name = "on", type = PortType.MESSAGE),
        @RequiredPort(name = "uiService", type = PortType.SERVICE, className = HomeDrawingService.class)
    })
    @Provides({
        @ProvidedPort(name = "on", type = PortType.MESSAGE),
        @ProvidedPort(name = "uiService", className = HomeDrawingService.class)
    })
```
#### Concurrency model
Each component port has its own concurrency context.

TBC NoneConcurrency port feature ??

## ComponentFragment
A component fragment is an abstract component type that can be used to build inheritance and composition relationship.

Example:
```java
    @DictionaryType({ @DictionaryAttribute(name = "name") })
    @ComponentFragment
    public abstract class abstractNamedComponent extends AbstractComponent {
    }

    @ComponentType
    public class XY extends abstractNamedComponent { // will inherit from dictionnary and port definition of abstractNamedComponent 
    }
```
## Channel type - channel instance
With Kevoree port to port binding is forbidden. The Channel instances are the medium that allows to bind ports and thus that carry the binding semantics.

Channel instances are deployed by fragments: one fragment on each node using FIFO semantics. ChannelFragment communicate with local ports but nor with remote ports.

Kevoree is delivered with a library of ChannelFragment (org.kevoree.library.defaultChannels). For specific purposes other channels can be written.

