JavaScript is always hosted on an environment, mostly it is browser like Chrome. The host has the **JavaScript engine** that executes JavaScript code. They are many different types of engine like Google V8 engine that is used in Google Chrome. There also others like Spider monkey and JavaScript core. 
First thing that happens inside the engine is that our code is parse by a **parser**, that basically reads our code line by line and checks if the syntax of the code we have given is correct. If we make some mistake it throws an error and stop execution. If everything is correct then the parser produced a data structure know as **Abstract Syntax Tree** which then translated into **Mechine Code**. This code is no longer JavaScript code but the code or set of instruction that can be executed by computer processor. It is only when our code is converted to mechine code actually runs and does it's work. 
![](http://i65.tinypic.com/2lmtn9u.jpg)
## Execution Contexts and The Execution Stack
 All JavaScript Code need to run in an environment and these environments are called execution context. So in simple words we can say that an Execution Context is like **a box, a container, or a wrapper which stores variables and in which a piece of our code is evaluated and executed**. 
### Global Execution Context:
* Code that is not in any function.
* Associated with the **Global Object**
* In the browser, that's the window object. 
![](http://i68.tinypic.com/x5e15w.jpg)


