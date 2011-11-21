KevScript is a scripting language that allows to modify a model, either from the kev script window of the graphical editor, or from a java source code
###The command tblock surounds  other script commands
    tblock { <script commands> }
###Kev script commands
<table border="1">
<tbody>
<tr>
<th style="text-align: center;"><strong>Syntax</strong></th>
<th style="text-align: center;"><strong>Description</strong></th>
<td style="vertical-align: top; text-align: center;"><strong>Options<br>
</strong></td>
</tr>
<tr>
<td><name>addNode &lt;name&gt; : &lt;nodeType&gt;<nodeType></nodeType></name><br>
</td>
<td style="text-align: center;"> Node creation <br>
<node name=""><nodeType><node name=""> </node></nodeType></node></td>
<td style="vertical-align: top;">Node creation with a specific
network address <br>
addNode : network {"KEVOREE.remote.node.ip"="192.168.1.105"}</td>
</tr>
<tr>
<td>addNode &lt;node name&gt; : &lt;nodeType&gt; <node name=""> </node></td>
<td style="text-align: center;">Node removal</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr>
<td>addComponent &lt;component Name&gt;@&lt;node name&gt; :
&lt;component type&gt;<component name=""><node name=""> <component
type=""> </component></node></component></td>
<td style="text-align: center;"> Component Instance creation</td>
<td style="vertical-align: top;">&nbsp;addComponent &lt;component
Name&gt;@&lt;node name&gt; : &lt;component type&gt; {&lt;attribute
name&gt; = "value", ...}</td>
</tr>
<tr>
<td style="vertical-align: top;">removeComponent &lt;component
Name&gt;@&lt;node name&gt;</td>
<td style="vertical-align: top; text-align: center;">Component
Instance removal</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr>
<td style="vertical-align: top;">moveComponent &lt;component
Name&gt;@&lt;node name&gt; =&gt; &lt;node name&gt;<br>
</td>
<td style="vertical-align: top; text-align: center;">Moving
component instance<br>
from one node to another</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr>
<td style="vertical-align: top;">addChannel &lt;channel name&gt;
: &lt;channel type&gt;</td>
<td style="vertical-align: top; text-align: center;">Channel
creation</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr>
<td style="vertical-align: top;">removeChannel &lt;channel
name&gt;</td>
<td style="vertical-align: top; text-align: center;">Channel
removal </td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr>
<td style="vertical-align: top;">bind &lt;component
name&gt;.&lt;port name&gt;@&lt;node name&gt; =&gt; &lt;channel name&gt;</td>
<td style="vertical-align: top; text-align: center;">Port binding</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr>
<td style="vertical-align: top;">&nbsp;&nbsp;&nbsp; unbind
&lt;ComponentName&gt;.&lt;PortName&gt;@&lt;NodeName&gt; =&gt;
&lt;ChannelName&gt;</td>
<td style="vertical-align: top; text-align: center;">Binding
removal<br>
</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
</tbody>
</table>

TBC

    updateDictionary
    addGroup
    removeGroup
    createComponentType
    createChannelType
    addPortType
    addLibrary
    removeLibrary
    addToGroup
    removeFromGroup
    network

### Kev script Editor and Interpreter
Using kev script editor and interpretor from the Kevoree graphical editor
KevScript -> Open Editor
Calling kev script interpretor from a node.

![KevScript Editor](https://github.com/dukeboard/kevoree/raw/master/kevoree-docs/figures/KevScript/kevScript.png)

The interface org.kevoree.api.service.core.script.ScriptInterpreter gives access to the script interpreter. See below an example of use.
<pre><code>bundleContext = ((Bundle) this.getDictionary().get("osgi.bundle")).getBundleContext();
ServiceReference sr bundleContext.getServiceReference(ScriptInterpreter.class.getName());
ScriptInterpreter kevScriptInterpreter = (ScriptInterpreter) bundleContext.getService(sr);
String script = "tblock { ... addComponent ...  }";
kevScriptInterpreter.interpret(script);
</pre></code>

### Examples

The KevScript below shows a simple example that creates two KavaSeNode with the component FakeConsole then adds a RestGroup and SocketChannel. After, it update ports on RestGroup and SocketChannel.

<pre><code>
tblock 
{ 
 addNode node1 : JavaSENode
 addNode node2 : JavaSENode 
 addGroup sync: RestGroup 
 addToGroup sync *
 updateDictionary sync { port="8000"}@node1,{ port="8001"}@node2 
 addComponent fake1@node1 : FakeConsole { } 
 addComponent fake2@node2 : FakeConsole { } 
 addChannel  mysockChannel : SocketChannel {  }
 bind fake1.textEntered@node1 => mysockChannel
 bind fake2.showText@node2 => mysockChannel
 updateDictionary mysockChannel { port="9001"}@node1,{ port="90002"}@node2

}
</pre></code>

Here is the result of the execution :
![Runned KevscriptResult](https://github.com/dukeboard/kevoree/raw/master/kevoree-docs/wiki-pictures/runKevScript.png)