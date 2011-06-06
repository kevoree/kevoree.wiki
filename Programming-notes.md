## AbstractComponentType

The class AbstractComponentType provides several methods for programming component type.

### public HashMap<String, Object> getDictionary()

Allows access to the dictionary of the instance.

By default the dictionnary contains at least one entry : **osgi.bundle** that is used to get the Bundle reference of the instance.
```java
    org.osgi.framework.Bundle bundle = (Bundle) this.getDictionary().get("osgi.bundle");
    org.osgi.framework.ServiceReference sr = bundle.getBundleContext().getServiceReference("serviceName");
```
### public '<T'> getPortByName(String name, Class'<T'> type)

### public Object getPortByName(String portName)

Get a port reference from its name, and possibly with its type : MessagePort or specific.
```java
    getPortByName("messagePort", MessagePort.class).process("message");
    getPortByName("servicePort", ServiceInterface.class).method(...);
```

### public Boolean isPortBinded(String portName)

To know if a port is bound or not.

```java
    if (isPortBinded("messagePort")) {
       MessagePort p = getPortByName("messagePort", MessagePort.class);
       if (p != null) {
           p.process(object);
       }
    }
```

## MessagePort

As shown in the examples above, MessagePort interface provide a method for sending message : 

```java
public void process(Object o);
```

## AbstractChannelFragment

Class that can be extended to provide new channel types.


## Model Reconfigure

How to reconfigure dynamically a node from a model saved in a file ?

```java
        //Get a model handler reference
        bundleContext = ((Bundle) this.getDictionary().get("osgi.bundle")).getBundleContext();
        ServiceReference sr = bundleContext.getServiceReference(KevoreeModelHandlerService.class.getName());
        modelHandler = (KevoreeModelHandlerService) bundleContext.getService(sr);

        String modelFileName = "...";
        modelHandler.updateModel(KevoreeXmiHelper.load(modelFileName));
```

How to listen to a model reconfiguration ?

```java
        //Get a model handler reference
        bundleContext = ((Bundle) this.getDictionary().get("osgi.bundle")).getBundleContext();
        ServiceReference sr = bundleContext.getServiceReference(KevoreeModelHandlerService.class.getName());
        modelHandler = (KevoreeModelHandlerService) bundleContext.getService(sr);

        //Register a listener to catch the end of the first model deploy
        MyModelListener myModelListener = new MyModelListener();
        modelHandler.registerModelListener(myModelListener);

        ...

        //Create the model listener
        public class MyModelListener implements ModelListener {
           @Override
           public void modelUpdated() {
              ....
           }
        }
```