## Variables:
### Primitive Javascript Data Types:
**Note** Primitive means that they are just objects. 
* **Number:** Floating point numbers, for decimals and integers. JavaScript numbers are always in decimals compare to other languages. 
* **String:** Sequence of characters, used for text.
* **Boolean:** Logical data type that can only be true or false.
* **Undefined:** Data type of a variable which does not have a value yet.
* **Null:** Also means 'non-existence'. 
JavaScript has **Dynamic Typing**, which means javascript figures out the data type of variable on the fly meaning we can change the data type of variable later in the code. 
```javascript
var name = 'Kashif';
console.log(name);

var lastName = 'Mahmood';
console.log(lastName);

var age = 33;
console.log(age);

var fullAge = true;
console.log(fullAge);

```
### Variable Mutation and Type Coercion
```javascript
var name = 'Kashif';
var age = 33;
//console.log(name + age);
``` 
JavaScript coverts data types on the go. For example in the above code when we print name and age, it will convert age as a string and print out will be "Kashif33".But if we do the following:
```javascript
console.log(age + age);
```
It will treat age as an integar and print out will be 66.

In JavaScript we can make two or more variables at a time and we do not have to have define it's value. 

## Operators
In JavaScript we have operator precedence. For more details on Precedence go to [this link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence)
```javascript

var now = 2016;
var birthYear = now - 26;

birthYear = now - 26 * 2;
//2016 - 52
//1964

console.log(birthYear);

var ageJohn = 30;
var ageMark = 30;

ageJohn = ageMark = (3 + 5) * 4 - 6;
//ageJohn = ageMark = 26
//ageJohn = 26

ageJohn++;
ageMark *= 2;
ageMark = ageMark * 2;

console.log(ageJohn);
console.log(ageMark);
```
## IF/Else 
When we use 
if(23 == "23") JavaScript will covert the 23 on the left to a string as well. But if we do if(23 === "23") Javascript will actually check the type of variable or value on the both sides. 
```javascript
var name = 'John';
var age = 26;
var isMarried = 'yes';

if (isMarried === 'yes') {
    console.log(name + ' is married!');
} else {
    console.log(name + ' will hopefully marry soon :)');
}

isMarried = true;

if(isMarried) {
    console.log('YES!');
} else {
    console.log('NO!');
}

if(isMarried) {
    console.log('YES!');
}

if (23 === "23") {
    console.log('Something to print...');
}
```
## Boolean Logic Switch Statments
![](http://i68.tinypic.com/2582ueu.jpg)
![](http://i63.tinypic.com/72exx2.jpg)
### Switch Statement
```javascript
var job = 'teacher';

job = prompt('What does john do?');

switch (job) {
    case 'teacher':
        console.log('John teaches kids.');
        break;
    case 'driver':
        console.log('John drives a cab in Lisbon.');
        break;
    case 'cop':
        console.log('John helps fight crime.');
        break;
    default:
        console.log('John does something else.');
```
## Functions
Imagine we have a piece of code which will be running again and again in our program. So instead of writing this code again and again we will write a function and call this function every time we need it in our program. 
```javascript
function calculateAge(yearOfBirth) {
    var age = 2016 - yearOfBirth;
    return age;
}

var ageJohn = calculateAge(1990);
var ageMike = calculateAge(1969);
var ageMary = calculateAge(1948);


function yearsUntilRetirement(name, year) {
    var age = calculateAge(year);
    var retirement = 65 - age;
    
    if (retirement >= 0) {
        console.log(name + ' retires in ' + retirement + ' years.');
    } else {
        console.log(name + ' is already retired.');
    }
}


yearsUntilRetirement('John', 1990);
yearsUntilRetirement('Mike', 1969);
yearsUntilRetirement('Mary', 1948);
```
### Function vs Expressions:
Function produces an immediate product while functions don't. 
```javascript
//Expressions
3 + 4;
var x = 3;

//statements
if (x === 5) {
    //do soemthing
```
## Arrays

```javascript
var names = ['John', 'Jane', 'Mark'];
var years = new Array(1990, 1969, 1948);

console.log(names[2]);
names[1] = 'Ben';
console.log(names);


var john = ['John', 'Smith', 1990, 'designer', false];

john.push('blue');
john.unshift('Mr.');
john.pop();
john.shift();
console.log(john);

if (john.indexOf('teacher') === -1) {
    console.log('John is NOT a teacher.');
}
```
## Objects
```javascript
var kashif = {
    name: 'Kashif',
    lastName: 'Mahmood',
    yearOfBirth: 1990,
    job: 'Programmer',
    isMarried: true
};

console.log(john.lastName);
console.log(john['lastName']);

var xyz = 'job';
console.log(john[xyz]);

john.lastName = 'Miller';
john['job'] = 'programmer';

console.log(john);




var jane = new Object();
jane.name = 'Madiha';
jane.lastName = 'Mahmood';
jane['yearOfBirth'] = 1996;
jane['job'] = 'teacher';
jane['isMarried'] = true;

console.log(jane);
```
### Objects and Method
```javascript
var Kashif = {
    name: 'Kashif',
    lastName: 'Mahmood',
    yearOfBirth: 1990,
    job: 'Programmer',
    isMarried: true,
    family: ['Yasir', 'Kinza', 'Ayeza'],
    calculateAge: function () {
        return 2018 - this.yearOfBirth;
    }
};

//console.log(Kashif.calculateAge(1970));
console.log(Kashif.calculateAge());

var age = Kashif.calculateAge();
Kashif.age = Kashif;

console.log(Kashif);



//v2.0
var madiha = {
    name: 'Madiha',
    lastName: 'Mahmood',
    yearOfBirth: 1996,
    job: 'teacher',
    isMarried: false,
    family: ['Ansa', 'sadeed', 'shehbaz'],
    calculateAge: function () {
        this.age = 2018 - this.yearOfBirth;
    }
};

madiha.calculateAge();
console.log(madiha);


var parth = {
    yearOfBirth: 1993,
    calculateAge: function () {
        this.age = 2018 - this.yearOfBirth;
    }
};

parth.calculateAge();
console.log(parth);
```
## Loops and Methods
```javascript
for (var i = 0; i < 10; i++) {
    console.log(i);
}
*/

/*
0, true, print 0, update i to 1
1, true, print 1, update i to 2
.
.
.
9, true, print 9, update i to 10
10, FALSE, end loop!
*/

/*
var names = ['John', 'Jane', 'Mary', 'Mark', 'Bob'];

// for loops
for (var i = 0; i < names.length; i++) {
    console.log(names[i]);
}

for (var i = names.length - 1; i >= 0; i--) {
    console.log(names[i]);
}


// while loops
var i = 0;
while(i < names.length) {
    console.log(names[i]);
    i++;
}

// break and continue
for (var i = 1; i <= 5; i++) {
    console.log(i);
    
    if (i === 3) {
        break;
    }
}

for (var i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }
    
    console.log(i);
}
```