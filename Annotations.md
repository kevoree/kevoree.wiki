### Class Annotations
**@ComponentType**

Specifies that the annotated Class is a Kevoree ComponentType. ComponentTypes can inherit ports and behavior from ComponentFragments it extends. A ComponentType can also extend another ComponentType.

    @ComponentType
    public abstract class Sample extends AbstractComponentType {
    ...
    }


**@ComponentFragment**

The annotated Class is considered as a partial definition of a ComponentType. ComponentFragments can be used to define ports and bahavior common to a family of components. A ComponentFragment cannot be instantiated. It can be extended, by either another ComponentFragment or a instantiable ComponentType.

    @ComponentFragment
    public abstract class AbstractSample extends AbstractComponentType {
    ...
    }

**@Library**

The Library annotation is used to specify in which logical set of components the ComponentType must be stored. The annotation has a unique attribute 'name' used to specify the library name.

    @Library(name = "libname")


**@RequiredPort**

Specifies an output port of a component type or of a component fragment.
A required port can be of type MESSAGE or SERVICE (default), optional or not (default).
A SERVICE port have to be specialized by an interface. 
By default, a port is invoked by the process() method, if an interface has been specified it is invoked by the methods of the interface. See [[Programming notes]] for more details.

    @RequiredPort(name = "p1", type = PortType.MESSAGE)
    @RequiredPort(name = "p2", type = PortType.SERVICE, className = <interfaceName>.class, optional = true)

**needCheckDependency option on required port**

**needCheckDependency** option is a boolean attribute of a required port. If a port is defined with this attribute set to true, it means that start and stop of instances will be planified according to this port dependency. If the attribute needCheckDependency of a port is set to false, it means that this port will not be considered during start and stop planification.The default value of this attribute is false.

As a consequence, if a required port is used during start or stop method of a component type, then it is strongly recommended to set its needCheckDependency attribute to true.

    @RequiredPort(name = "uiService", type = PortType.SERVICE, className = HomeDrawingService.class, needCheckDependency = true)

**@requires**

Is used to group the list of required ports of a component type or of a component fragment.

    @Requires ({
        @RequiredPort(name = "p1", type = PortType.MESSAGE),
        @RequiredPort(name = "p2", type = PortType.MESSAGE)
    })


**@ProvidedPort**

Specifies an input port of a component type or a component fragment.

A provided port can be of type MESSAGE or SERVICE (default).

**@Provides**

Is used to group the list of provided ports of a component type or of a component fragment.

    @Provides({
        @ProvidedPort(name = "p1", type = PortType.MESSAGE),
        @ProvidedPort(name = "p2", type = PortType.SERVICE, className =  <className>.class)
    })


**@DictionaryType, @DictionaryAttribute**

A dictionary can be associated to each component type or component fragment. A dictionaryType is a list of dictionaryAtributes. Dictionary is used to set configuration values on component instances.

A dictionaryAttribute has a name, it can have default value and can be optional (by default not)

    @DictionaryType({
        @DictionaryAttribute(name = "a1"),
        @DictionaryAttribute(name = "a2", defaultValue="xyz", optional=true)
    })


### Method annotations

The Kevoree method annotations allow to specify the mapping between the methods of a component type and 

* its life-cycle: start, stop, update,

* its provided ports.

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

@Update method is called during a deployment phase when the attributes values of an instance are updated. It is typically used to read the updated values of the component dictionary. @Update method is optionnal.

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