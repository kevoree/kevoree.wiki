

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
To get rid of this issue, please consider using the Kevoree [slots](#slots) mechanism.

##_**Status**_ 
<font color=RED>
Not implemented yet.  

CheckCase of @ComponentFragment of java interfaces
</font>    

#<a name="#slots">Composition By Slots (CBS)</a>

## Static (instance spécifique et nomée)   
`@Slot(class :ComponentType, name :String)`

## Dynamique (Déclarée par interface)   
	- Basée sur une interface (java) existante « @Slot sur classe abstraite »   
	- Basée sur une extraction d’interface depuis un type concret  « @SlotFrom » existing component    

<pre><code></code></pre>