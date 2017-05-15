# Welcome to the Java-9 Modularity

Java 9 is about to release with many new enhancements and one important feature is module-system, also called as Jigsaw or Java 9 modularity. Modularity is a general concept in the world of software development, it applies to implement an application as a number of unique modules, rather than as a single monolithic application. A standardized interface is used to enable the modules to communicate among them. This may help application to minimize coupling, optimize development, and reduce system complexity that is why a native support for Java modularity was required very much. 

Let's see what Java 9 is providing to build a true modular application, where Java 9 is maintaining backwards compatibility as well, developers can still write and developed application in previous fashion, will discuss what really need to build a modular application and its advantages. But before that let’s see how the existing approach is unable to achieve modularity in true sense.

## Challenges or problem in older approach
* Classpath or JAR hell
* Shortcomings with JAR as modular solution
* Shortcomings with Packages as  modular solution
* Shortcomings with Classes and Objects as modular solution

### Classpath or JAR hell
A number of scenarios could lead an application runtime configuration to this condition.
In previous version of JAVA, JRE allows for arbitrarily JAR loading mechanisms, classpath has no structure it could be very long and lengthy, developer does not know that all classes mapped on the classpath, really exist and will be loaded, it can be only confirmed only at run-time when application runs to specific code path.

Let’s consider a situation where a Java application developer provides an updated version of the application and it is packaged in a JAR file with the exact same name as the old version. The Java runtime environment provides no validation facilities for determining the correct JAR file. The runtime environment will simply load classes from the JAR file that it finds first in any of classpath. This could leads to unexpected behaviour because it is not clear which version of JAR is loaded at runtime.

Another example of JAR hell could be where two or more module in same application depends on different versions of a third-party library. Using standard class-loading facilities, only one version of the third-party library will be available at runtime, leading to errors in at least one module or process.

### Shortcomings with JAR as modular solution
JAR files have no intrinsic uniqueness, apart from a rarely used version number, which is hidden in JAR’s manifest file. The JAR file and the optional manifest are not used as modularity conventions within the Java runtime environment. So the package names of classes in the file and their participation in a classpath are the only parts of the JAR structure.
JAR does not have encapsulation any class in the classpath can access another class in any JAR. JAR’s simply provides the illusion that code is separated any malicious code can also access any public class and harm the application.

In short, JARs tries to attempt to achieve modularization, but they don't fulfil all the requirements for a true modular environment. No Structure, no encapsulation, one jar can access another jar code and work as a monolith application, which decries maintainability 

### Shortcomings with Classes and Objects as modular solution
Java classes and objects are unable to provide modular constructs in true sense in spite it follows the object-oriented programming where Java stresses and sometimes enforces uniqueness, data encapsulation, and loose coupling but still object orientated approach does not solve the problems like: Identity at the object level is unreliable, interfaces are not versioned and classes are not unique at the deployment level. Loose coupling is just a practice, but not enforced in java. 

### Shortcomings with Packages as a modular solution
A package provides some abstraction to the Java programming. They have facilities for unique coding namespaces and configuration contexts. But, package conventions are easily circumvented, frequently leading to an environment of dangerous compile-time couplings. At present modularity in Java accomplished using package namespaces, JavaBeans conventions, and with framework configurations like Spring. Java provides package namespaces and scope visibility to use as a tool for creating modular compile-time and deployment-time mechanisms. But these language features are easily avoidable and does not force developer to implement in true sense.


***

### JAR vs Java 9 Modules
![](https://github.com/karoonakar/Java-9/blob/master/img/jar_vs_modules.png)

**_Note:_ Above comparison does not mean that in JAVA 9 JAR’s are replaced by modules, JAR’s are still used but now a JAR can be a modular jar. A modular jar is very similar to a regular jar, but it also contains a compiled module-info.class.**

***

### Modularity in Java 9 achieved through following three areas:

* A Modular JDK and JRE
* Encapsulating internals of JDK and JRE 
* A modular system for application developers

The module system (JSR 376 and JEP 261), is integrated into JDK 9. While the modularisation of the JDK and hiding platform internals offer a lot of benefits, Modularity as an architectural principle helps creating maintainable code. In a modular code base changes to implementation code are much better isolated, making it easier to reason about changes. For example rt.jar (runtime.jar) in JDK was a single monolith jar which was around 20 year old and managing change, adding new feature along with maintain backward compatibility was very challenging.

![](https://github.com/karoonakar/Java-9/blob/master/img/jdk9_modules.png)
 
In Java 9 Java.base is the module where all modules are implicitly dependent on it. Every arrow indicates a uni-directional dependency between modules. For example, java.xml depends on java.base. Every module implicitly depends on java.base this implicit dependency is only shown when java.base is the sole dependency for a given module, as is the case with java.xml In other case For example, java.logging has many incoming dependencies, meaning it used by many other platform modules.
Another thing to note is how all dependencies point downward. There are no cycles in this graph. That’s not by accident: the Java module system does not allow circular dependencies between modules.
Modules like jdk.httpserver, are not part of the Java SE specification they belongs to Java EE. They share the java.* prefix for module names. Modules like jdk.httpserver contain implementations of tools and APIs. Where such implementations live is not mandated by the Java SE specification, but of course such modules are essential to a fully functioning Java platform. There are many more modules in the JDK, most of them in the jdk.* namespace. There are two important modules java.se and java.se.ee. These are so-called aggregator modules and they serve to logically group several other modules. 

**_Note:_ Full list of platform modules can be found by running command java --list-modules**

### Advantage of Java 9 Modularity
A full-featured and efficient Java module system facilitates separation of code into distinct, easily understood, and loosely coupled modules. Dependencies are clearly specified and strictly enforced. Provide facility to allow modules to be upgraded without having a negative impact on other modules.
Modularity enables TDD and agility genuinely to do functional testing in isolation and engage in parallel development during a given sprint of project. This increases efficiency throughout the entire software development lifecycle.
Java modularity also provides feature to manage images, where it helps to create portable and light weight executable images which can be plugged easily with tools like Dockers.

**What is a Module:** A Module has name, it groups related code and is self-contained, and it expresses list of dependencies what it needs to complete its functionality. The name of module follows similar to the package convention, e.g. org.code.mymodule, to avoid conflicts.

 ![](https://github.com/karoonakar/Java-9/blob/master/img/java_9_module.png)
 

### There are three key attributes of Modularity

**Strong Encapsulation:** - Hides internal implementation and clear public API

**Well-defined interfaces:** - Well defined interface for interaction, achieved with export keyword, Modules provide a list of all the packages of this particular module that are considered public API and thus usable by other modules. If a class is not in an exported package, no one outside of your module can access it – even if it is public. **The keyword export takes package name as parameter.**

**Explicit Dependencies:** - List all required modules which are dependencies, achieved with  requires keyword provides list of modules that this module depends on – all public types that those modules export are accessible by the module in question. The Jigsaw team is trying to establish the phrase “reading another module”. **The keyword requires take module name as parameter.**

**_Note: -_ Modules are defined into a file call module descriptor and if any package is not listed with export keyword will be encapsulated, not accessible by any other module and treated as internal to the module.**

There is a shift from Java 8, every public type on your classpath is accessible by every other type. With Jigsaw, accessibility of Java types evolves from.

### Java8 vs Java 9 Access Modifiers
![](https://github.com/karoonakar/Java-9/blob/master/img/java_9_access_modifiers.png)

### Creating first Module
In order to create module, a module descriptor “module-info.java” is used. To declare a module, a new keyword module is used, followed by the module name. The name must match the name of the directory containing the module descriptor. A module is generally more than just a descriptor, it provides a strategy where developer can provide right interface to the module and keep internal package encapsulated into module. Following is the structure of a typical module

`module <ModuleName> `
`{`
`requires <ModuleName>;`
`exports <Package Name>; `
`}`

### Module Resolution
In Java-9 module resolution is taken care by JDK at both compile and runtime. JDK uses module descriptors (module-info.java) to resolve the right modules when compiling and running modules. Modules are resolved from the module path, as compare to classpath.  Classpath is a flat list of types, whereas the module path only contains modules. 

Module descriptor has information on what packages they export, making the module path efficiently indexable and which module they require. The Java runtime and compiler know exactly which module to load from the module path when looking for types from a given package. In previous approach they scan through the whole classpath was the only way to locate an arbitrary type. When we run an application packaged as module, we need all of its dependent modules also. Module resolution is the process of computing a minimal required set of modules given a dependency graph and a root module chosen from that graph.

### Readability  
Readability is managed between modules through requires clauses in the module descriptor. By definition, every module reads itself and module that requires another module reads the other module but Readability is not transitive by default.

![](https://github.com/karoonakar/Java-9/blob/master/img/java_9_module_hierarchy.png)

In above dependency diagram java.desktop does not read java.xml through java.prefs, java.desktop can access types from the java.util.prefs package. However, java.desktop cannot access types from java.xml through its dependency on java.prefs. it is a design trade-off that how we want to manage dependency, transitive dependency can be managed by keyword transitive.

Let’s take an example where “Main” module requires a module “Library” and Library has dependency on three different modules and “Main” prefers to read all packages through “Library” module.

![](https://github.com/karoonakar/Java-9/blob/master/img/module_transitive_readability.png)

The above module dependency will be described as follows.

`module application {`
`requires library;`
`}`

`module library {`
`requires transitive library.part1;`
`requires transitive library.part2;`
`requires transitive library.part3;`
`}`


`Command to compile a modular application =>`
`Command to run a modular application => `
