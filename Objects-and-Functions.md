## Everything is an object (Well almost):
In Javascript we have two types of values: primitives and objects. 
### Primitives:
* Numbers
* Strings
* Booleans
* Undefined
* Null
### Everything Else is an Object
* Arrays
* Functions
* Dates
* Wrappers for Numbers, strings, Booleans ...**IS AN OBJECT**
## Object Oriented Programming
* Objects interacting with one another through methods and properties;
* Used to store data, structure applications into modules and keeping code clean. 
## Constructors and Instances in JavaScript
![](http://i65.tinypic.com/2cxaweo.jpg)
## Inheritance 
Inheritance in general is when one object is based on another object. It's when object get access to another object's properties. 
![](http://i65.tinypic.com/2mxmse9.jpg)
## Prototype:
JavaScript is prototype based language, which means inheritance works by using something called prototype. That means each and every javaScript object has a prototype property that make inheritance possible. 
* Every JavaScript object has a **Prototype Property**, which makes inheritance possible in JavaScript.
* Prototype property of an object is here we put methods and properties that we want other objects to inherit;
* That constructor's prototype property is **NOT** the prototype of constructor itself, it's prototype of **ALL** instances that are created through it.
* When a certain method (or propert) is called, the search starts in the object itself, and if it cannot be found, the search moves on to the object's prototype. 
**This continues until the method is found: prototype chain.**
![](http://i65.tinypic.com/amywbd.jpg)
```JavaScript
var Person = function(name, yearOfBirth, job){
    this.name = name;
    this.yearOfBirth = yearOfBirth;
    this.job = job;
    this.calculateAge = function(){
        console.log(2018 - this.yearOfBirth);
    }
}

var kashif = new Person ('Kashif', 1985, 'Programmer');
kashif.calculateAge();
```
**Only Issue with this code would be that if we have, let's say, 1 million Persons, all of them will have the copy of calculateAge function. We don't ant to do that. What we can do is the following by using JavaScript Inheritance.**
```JavaScript
Person.prototype.calculateAge = 
    function(){
        console.log(2018 - this.yearOfBirth);
    };

```
##Creating Objects (Object.create):
One of the biggest benefit of **Object.create()** that it allows to implement a very complex structure in a easier way than function constructor. That is because it allows us to directly specify which object should be a prototype. 
```JavaScript
var personProto = {
    calculateAge: function() {
        console.log(2016 - this.yearOfBirth);
    }
};

var kashif = Object.create(personProto);
john.name = 'kashif';
john.yearOfBirth = 1985;
john.job = 'Programmar';

var madiha = Object.create(personProto, {
    name: { value: 'madiha' },
    yearOfBirth: { value: 1996 },
    job: { value: 'House Wife' }
});
```
## Primitives vs Objects
```JavaScript
var a = 23;
var b = a;
a = 46;
console.log(a);
console.log(b);
```
In this code the value of a will be 46 because we changed it later but the value of b will still be 23.
**Let's see how it works for the objects**
```JavaScript
var obj1 = {
    name: 'kashif',
    age: 33
};
var obj2 = obj1;
obj1.age = 18;
console.log(obj1.age);
console.log(obj2.age);
```
We will see that after changing the age of obj1, the age of obj2 will be changed as well. That is the difference between primitives and objects. 
