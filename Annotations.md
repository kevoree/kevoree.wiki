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

Is used to groups ThirdParty dependencies.
    @ThirdParties({
        @ThirdParty(name="pax-logging", url="mvn:org.ops4j.pax.logging/pax-logging-api/1.5.3"),
        @ThirdParty(name = "org.entimid.framework", url = "mvn:org.entimid/framework")
    })

**@RequiredPort**

Specifies input ports of a component type or a component fragment.
A required port can be of type MESSAGE or SERVICE (default), optional or not (default).

TBC : filter, async

    @RequiredPort(name = "p1", type = PortType.MESSAGE)
    @RequiredPort(name = "p2", type = PortType.SERVICE, className = <className>.class)

**@requires**

is used to group required ports

**@ProvidedPort**

### Mapping Annotations
@Ports

@Port

### LifeCycle Annotations
@Start

@Stop

@Update