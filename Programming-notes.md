## AbstractComponentType

The class AbstractComponentType provides several methods for programming component type.

### public HashMap<String, Object> getDictionary()

Allows access to the dictionary of the instance.

By default the dictionnary contains at least one entry : **osgi.bundle** that is used to get the Bundle reference of the instance.

    org.osgi.framework.Bundle bundle = (Bundle) this.getDictionary().get("osgi.bundle");
    org.osgi.framework.ServiceReference sr = bundle.getBundleContext().getServiceReference("serviceName");

### public '<T'> getPortByName(String name, Class'<T'> type)

### public Object getPortByName(String portName)

Get a port reference from its name, and possibly with its type : MessagePort or specific.

    getPortByName("messagePort", MessagePort.class).process("message");
    getPortByName("servicePort", ServiceInterface.class).method(...);

### public Boolean isPortBinded(String portName)

To know if a port is bound or not.

    if (isPortBinded("messagePort")) {
       MessagePort p = getPortByName("messagePort", MessagePort.class);
       if (p != null) {
           p.process(object);
       }
    }

<font color=RED>_Do we need to describe other methods setDictionary, set(get)HostedPorts, setNeededPorts ?_</font>

# MessagePort

As shown in the examples above, MessagePort interface provide a method for sending message : 

**public void process(Object o);**


## AbstractChannelFragment

Class that can be extended to provide new channel types.


