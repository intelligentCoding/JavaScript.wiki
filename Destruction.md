Destructuring allows you to easily access the values of arrays or objects and assign them to variables. **Here's an example for an array:**
```javascript
const array = [1, 2, 3];
 const [a, b] = array;
 console.log(a); // prints 1
 console.log(b); // prints 2
 console.log(array); // prints [1, 2, 3]
```
**And here for an object:**
```javascript
const myObj = {
 name: 'Max',
 age: 28
 }
 const {name} = myObj;
 console.log(name); // prints 'Max'
 console.log(age); // prints undefined
 console.log(myObj); // prints {name: 'Max', age: 28}
``
**Destructuring is very useful when working with function**
**arguments. Consider this example:**
```javascript
const printName = (personObj) => {
 console.log(personObj.name);
 }
 printName({name: 'Max', age: 28}); // prints 'Max'
```
Here, we only want to print the name in the function but we
pass a complete person object to the function. Of course
this is no issue but it forces us to call **personObj.name**