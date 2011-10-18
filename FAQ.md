#  Frequently asked questions


### 1- When I run the JNLP version of kevoree editor or runtime, I'm stuck on downloading. What should I do?
 You may have to clean your JNLP application cache.  : javaws -Xclearcache




### 2- java.lang.NullPointerException during the compilation step  like below, you should check if you have braces put in the declaration of the dictionary.
`
[INFO] Processing 2 source files
[WARNING] An exception has occurred in apt (1.6.0_22). Please file a bug at the Java Developer Connection (http://java.sun.com/webapps/bugreport)  after checking the Bug Parade for duplicates. Include your program and the following diagnostic in your report.  Thank you.
[WARNING] java.lang.NullPointerException
[WARNING]         at com.sun.tools.apt.comp.Apt$AptTreeScanner.visitAnnotation(Unknown Source)
[WARNING]         at com.sun.tools.javac.tree.JCTree$JCAnnotation.accept(JCTree.java:1950)
[WARNING]         at com.sun.tools.javac.tree.TreeScanner.scan(TreeScanner.java:49)
[WARNING]         at com.sun.tools.javac.tree.TreeScanner.scan(TreeScanner.java:57)
[WARNING]         at com.sun.tools.javac.tree.TreeScanner.visitAnnotation(TreeScanner.java:293)
[WARNING]         at com.sun.tools.apt.comp.Apt$AptTreeScanner.visitAnnotation(Unknown Source)
[WARNING]         at com.sun.tools.javac.tree.JCTree$JCAnnotation.accept(JCTree.java:1950)
[WARNING]         at com.sun.tools.javac.tree.TreeScanner.scan(TreeScanner.java:49)
`



### 3- you should clean the package OSGI Standalone GUI and try to run again.
`
error: SysPackageConstants is already defined as object SysPackageConstants
public class SysPackageConstants {
`

