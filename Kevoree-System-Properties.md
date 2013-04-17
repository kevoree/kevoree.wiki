**node.name**: allow to specify the name of the node you are trying to start

**node.groupType**: allow to specify the group type of the default group you want to start on your node

**node.bootstrap**: allow to specify the bootstrap model you want to set on your node. 

**kevoree.log.level**: allow to specify the log level of the Kevoree core. (deprecated)

**node.update.timeout**: allow to specify the delay grant to perform an update (the delay is used for each action composing an update)

**node.gui.config**: allow to specify if the config gui must appear when the standalone.gui platform is started

**node.headless**: allow to specify the platform must be execute without gui.

**kevoree.offline** : only resolve deploy unit in local respository

**kcl.lazy** : activate kcl lazy loading strategy

eg :
 java -jar -Dnode.name="dom0" KevoreeRuntime.jar 