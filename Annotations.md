### Class Annotations
**@ComponentType**

Specifies a Kevoree component type.
    @ComponentType
    public abstract class Sample extends AbstractComponentType {
    ...
    }


**@ComponentFragment**

Specifies an abstract component type, from which a Kevoree component type can inherit.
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


**@Library**

Can be used to group logically component types and component fragments. A library has a name.

    @Library(name = "libname")


**@RequiredPort**

Specifies an output port of a component type or of a component fragment.
A required port can be of type MESSAGE or SERVICE (default), optional or not (default).
A SERVICE port can be specialized by an interface. 
By default, a port is invoked by the process() method, if an interface has been specified it is invoked by the methods of the interface. See [[Programming notes]] for more details.

<font color=RED>_filter, async not used ?_</font>

    @RequiredPort(name = "p1", type = PortType.MESSAGE)
    @RequiredPort(name = "p2", type = PortType.SERVICE, className = <interfaceName>.class, optional = true)

**@requires**

Is used to group the list of required ports of a component type or of a component fragment.


**@ProvidedPort**

Specifies an input port of a component type or a component fragment.

A provided port can be of type MESSAGE or SERVICE (default).

<font color=RED>_filter, async not used ?_</font>

**@Provides**

Is used to group the list of provided ports of a component type or of a component fragment.

    @Provides({
        @ProvidedPort(name = "p1", type = PortType.MESSAGE),
        @ProvidedPort(name = "p2", type = PortType.SERVICE, className =  <className>.class)
    })


**@DictionaryType, @DictionaryAttribute**

A dictionnary can be associated to each component type or component fragment. A dictionnaryType is a list of dictionnaryAtribute. Dictionnary is used to set configuration values on component instances.

A dictionnaryAttribute has a name, it can have default value (by default the string "default") and can be optional (by default not)

    @DictionaryType({
        @DictionaryAttribute(name = "a1"),
        @DictionaryAttribute(name = "a2", defaultValue="xyz", optional=true)
    })


### Method annotations

The Kevoree method annotations allow to specify the mapping between the methods of a component type and either 

* its life-cycle: start, stop, update,

* or its provided ports.

#### LifeCycle Annotations
**@Start**

@Start method is called when an instance is created. During the deployment phase, @start is called after port bindings, and dictionnary initialisation. @Start method is mandatory.

@Start method is typically used to get attributes values from the instance dictionnary.

    @Start
    public void myStart() {
        v = getDictionary().get("attribute");
        ...
    } 


**@Stop**

@Stop method is called when an instance is removed. It is called before removing its bindings. @Stop method is mandatory.

    @Stop
    public void myStop() {
        ...
    } 


**@Update**

@Update method is called during a deployment phase when the attributes values of an instance are updated. It is typically used to read the updated values of the compoennt dictionnary. @Update method is optionnal.

    @Update
    public void myUpdate() {
        v = getDictionary().get("attribute");
        ...
    }

#### Port annotation
**@Port**

Indicates the method that is called when a provided port is triggered. 

    @Port(name = "p1")
    public void triggerp1(final Object msg) {
        ...
    }

When the port is a service port associated to an interface, the method of the interface has to be specified.

    @Port(name = "p1", method = "m1")
    public void m(final Object msg) {
        ...
    }


**@Ports**

is used to group @port annotation, when a component method can be trigered by several port invocations,

    @Ports({
        @Port(name = "p1"),
        @Port(name = "p2")
    })
    public void m(final Object o) { ... }