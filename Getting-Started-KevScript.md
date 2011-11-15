KevScript is a scripting language that allows to modify a model, either from the kev script window of the graphical editor, or from a java source code

## Kev script commands


### Starting and ending script

The command tblock surounds  other script commands

    tblock { <script commands> }

<table border="1">
<tbody>
<tr>
<th style="text-align: center;"><strong>Syntax</strong></th>
<th style="text-align: center;"><strong>Description</strong></th>
<td style="vertical-align: top; text-align: center;"><strong>&nbsp;Options<br>
</strong></td>
</tr>
<tr style="font-weight: bold;" align="center">
<td colspan="3" rowspan="1" style="vertical-align: top;"><big>
Node</big></td>
</tr>
<tr>
<td><name>addNode &lt;name&gt; : &lt;nodeType&gt;<nodeType></nodeType></name><br>
</td>
<td style="text-align: center;"> Node creation <br>
<node name=""><nodeType><node name=""> </node></nodeType></node></td>
<td style="vertical-align: top;">Node creation with a specific
network address :<br>
addNode : network {"KEVOREE.remote.node.ip"="192.168.1.105"}</td>
</tr>
<tr>
<td>addNode &lt;node name&gt; : &lt;nodeType&gt; <node name=""> </node></td>
<td style="text-align: center;">Node removal</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr style="font-weight: bold;" align="center">
<td colspan="3" rowspan="1" style="vertical-align: top;"><big>Component</big></td>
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
component instance from one node to another</td>
<td style="vertical-align: top;"><br>
</td>
</tr>
<tr style="font-weight: bold;" align="center">
<td colspan="3" rowspan="1" style="vertical-align: top;"><big>Channel</big></td>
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
<tr style="font-weight: bold;" align="center">
<td colspan="3" rowspan="1" style="vertical-align: top;"><big>Binding</big></td>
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