## Node

A node is an abstraction of a runtime container. Typically it is a computer, an android device...
Nodes communicates with each others through a node network


## Component
A component is a closed entity, part of a system, that has responsibility. In practice it is similar to an object class. That means type relationships such as inheritance or composition are possible between components.

Example :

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

### Component features
#### ThirdParty dependancy
TBC

#### Dictionary
A component definition can contain parameters that are grouped in a dictionary. These parameters allows a first level of configuration. They can be optionally typed (really ?), they can be optional or mandatory, and they can be dynamically changed.

Example :

    @DictionaryType({
        @DictionaryAttribute(name = "increment", defaultValue="1", optional=true)
    @DictionaryAttribute(name = "initialValue")
    })
    @ComponentType
    public class Counter extends AbstractComponentType{
    ...
    }

#### Port
By default, several types of port exist:

- message port: asynchronous
- broadcast message port
- service port: synchronous

A component can have required ports (or input port) and provided ports (or output port).

Example:
    @Requires({
        @RequiredPort(name = "on", type = PortType.MESSAGE),
        @RequiredPort(name = "uiService", type = PortType.SERVICE, className = HomeDrawingService.class)
    })
    @Provides({
        @ProvidedPort(name = "on", type = PortType.MESSAGE),
        @ProvidedPort(name = "uiService", className = HomeDrawingService.class)
    })
