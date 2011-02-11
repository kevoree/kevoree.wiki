### Class Annotations
**@ComponentType**

Specifies a Kevoree component type.
    @ComponentType
    public abstract class Sample extends AbstractComponentType {
    ...
    }

**@ComponentFragment**

Specifies an abstract component type, from that a Kevoree component can extend.
    @ComponentFragment
    public abstract class AbstractSample extends AbstractComponentType {
    ...
    }

**@ThirdParty**

Is used to specify bundle dependency at component level.

**@ThirdParties**

Is used to group ThirdParty dependencies.
    @ThirdParties({
        @ThirdParty(name="pax-logging", url="mvn:org.ops4j.pax.logging/pax-logging-api/1.5.3"),
        @ThirdParty(name = "org.entimid.framework", url = "mvn:org.entimid/framework")
    })

**@RequiredPort**

Specifies an output port of a component type or a component fragment.
A required port can be of type MESSAGE or SERVICE (default), optional or not (default).

TBC : filter, async

    @RequiredPort(name = "p1", type = PortType.MESSAGE)
    @RequiredPort(name = "p2", type = PortType.SERVICE, className = <className>.class, optional = true)

**@requires**

Is used to group the list of required ports of a component type or of a component fragment

**@ProvidedPort**

Specifies an input port of a component type or a component fragment.

A provided port can be of type MESSAGE or SERVICE (default).

TBC : filter, async

**@Provides**

Is used to group the list of provided ports of a component type or of a component fragment.

    @Provides({
        @ProvidedPort(name = "p1", type = PortType.MESSAGE),
        @ProvidedPort(name = "p2", type = PortType.SERVICE, className =  <className>.class)
    })

### Method annotations

The Kevoree method annotations are of two kinds.  They allow to specify the mapping between the methods of a component type and 
* its life-cycle: start, stop, update
* its provided ports  

#### LifeCycle Annotations
@Start
Indicates the component method that will be called at a end of a deployment phase, that is after a component instance has been installed, its ports have been bound, and its properties initialised. Start method is optional. @start method is mandatory.

    @Start
    public void start() {
        ...
    } 

@Stop

@Update

#### Port annotation
@Ports

@Port