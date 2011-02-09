<a name="top"/>
Kevoree offers 3 composition mechanisms. 
Inheritance of component interface, inheritance of component (interface plus behavior) and component slots.
This page describes in details the differences between those three mechanisms.

#Component Interface Inheritance (C2I)
This mechanism makes it possible to **aggregate** or **reuse** the contract/interface of an existing component.

For example, you'd like to implement a new _Timer_ component, but do not want to rewrite the contract, and just reuse the same as the existing _Timer_ component.

Another use case for this mechanism would be to add a _log_ port to a _Timer_ component to create a _TimerWithLog_. In this case you want to define a new _log_ port on the _TimerWithLog_ and aggregate the ports of the existing _Timer_.

To do so, you just have to place an annotation `@InheritsContractFrom(class : Class)` on the implementation class of your new component.

##Multiplicity
A component definition can aggregate contracts from 1 or more component(s) type(s).


<font color=orange>
##WARNINGS
</font>
This mechanism is strictly identical to the java interface implementation. This means that if the inherited component contract evolves, the contract of components that inherits from it evolves also.    
To control this natural evolution, two solutions:  
1) Do specify the library version of the inherited component used    
2) Use the Kevoree _Template_ mechanism

##_**Status**_ 
<font color=RED>
Not implemented yet.  

CheckCase of @ComponentFragment of java interfaces
</font>    
    
[Back on top](#top)
#Component Inheritance (CI)

Basically, Component Inheritance is intended to be used to extract into a **Component Fragment**, a behavior and its associated component contract. A Component Fragment is not a final component and can not be instanciated.

For instance, a component designer may want all its component to have a specific port and an associated common behavior. Let say, all components have a _sayHello_ _ProvidedPort_ and this port, when activated, prints "hello" into the log.  
This shared _Fragment_ of component have to be defined into java class:
<pre><code>
@ProvidedPort(name="sayHello", type=PortType.Message)
@ComponentFragment
public abstract class SayHelloFragment {
	
	@Port(name="sayHello")
	public void doSayHello(Object message) {
		logger.info("Hi from" + getClass().getName());
	}
}
</code></pre>

This _Fragment_ is then used to create an instanciable component type by inheriting from the java class:

<pre><code>
@ProvidedPort(name="getTemperature", type=PortType.Service, class=TempSensor.class)
@ComponentType
public class TempSensorComponent extends SayHelloFragment {
	
	@Port(name="getTemperature", method="get")
	public int temp() {
		return 20;
	}
}
</code></pre>

A component type can also inherit from another component type.

<font color=orange>
##WARNINGS
</font>
Being based on the Java inheritance mechanism, it is **not possible** to inherit from more than one component.  
To get rid of this issue, please consider using the Kevoree [Slots](#slots) mechanism.

##_**Status**_ 
<font color=RED>
Not implemented yet.  

</font>    
[Back on top](#top)

#Composition By Slots (CBS) <a name="slots" />
The Kevoree component model keeps a strong separation between types and instances. The component composition mechanism makes it difficult to keep this strong separation.  
To face this problem, component composition in Kevoree is based on Slots.  
The principle of slots is to create a hole in a component type. This hole is defined by a component contract.
It is filled at runtime by the Kevoree execution environment, by a component instance that conforms to the specified contract.  
Slots can be split into two main categories: _Static_ and _Dynamic_ slots.

## Static Slots (CBS<sup>3</sup>)
Static slots not only define the component contract to be respected, but also point out the specific component type to be used to fill the slot.  
The runtime then creates an instance of the specified component type and inject it into the component instance owning the slot.

<pre><code>
@Slot(componentType : Class)
private ComponentType slotA;
</code></pre>

## Dynamic
In case of dynamic slots, the component only declares the required interface of the slot. Thus, the concrete type of the instance available at runtime is never known and the selection is delegated to the runtime. This declaration can be done using two annotations:  
`@Slot(contract : Class)` where the contract here is a Java interface owning a component contract (annotated).  
`@SlotFrom(componentType : Class)` where the component type can be a real component, but only its contract will be extracted.

In both cases, the runtime will provide the component with a component instance compliant to the contract.

[Back on top](#top)

<!--
<pre><code></code></pre>
-->
