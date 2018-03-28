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
### The Execution Context in Detail:
We can associate Execution Context with an object. An object has three properties. 
1. Variable Object (VO):
* * That contains functions arguments, inner variable declaration as well as function declaration. 
2. Scope Chain:
* *  Which contains current variable objects and variable objects of all it's parent. 
3. "This" Variable. 
How this **Executed Context is actually created. 
![](http://i68.tinypic.com/21deo0z.jpg)
### Variable Object (VO):
![](http://i66.tinypic.com/2u630af.jpg)
### Scoping:
* Scoping answers the question "Where can we access a certain variable. 
* **Each new function creates a scope:** The space/environment, in which the variables it defines accessible. 
* **Lexical Scoping:** a function that is lexically within another function gets access to the scope of the outer function. 
![](http://i63.tinypic.com/1912k1.jpg)
**How this is gonna work?**
```javascript
var a = 'Hello!';
first();

function first() {
    var b = 'Hi!';
    second();

    function second() {
        var c = 'Hey!';
        console.log(a + b + c);
    }
}
```

**Solution**
Hello!,Hi,Hey!

### Execution Stack vs Scope Chain
![](http://i68.tinypic.com/2ql77t5.jpg)
**Execution Stack doesn't determines the scope of variables it is actually the order functions are written in.**
### "this" Keyword:
* In a regular function the this keyword points at the global object, (the window object, in the browser).
* Method Call: The this variable points to the object that is calling the method.
### "this" keyword in practice:
```javascript
var kashif = {
    name: 'Kashif',
    yearOfBirth: 1985,
    calculateAge: function() {
        console.log(this);
        console.log(2018 - this.yearOfBirth);
        
        function innerFunction() {
            //This will actually call kashif object. 
            console.log(this);
        }
        innerFunction();
    }
}
```
**Here is something interesting**
```javascript
kashif.calculateAge();

var mike = {
    name: 'Mike',
    yearOfBirth: 1984
};


mike.calculateAge = kashif.calculateAge;
mike.calculateAge();
```
when we call the mike calculateAge function by Kashif calculateAge function, the "this" key word actually refferst to mike object not Kashif object. 
