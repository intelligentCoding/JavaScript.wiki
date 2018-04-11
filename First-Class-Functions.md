Since functions are also objects, they can do same functions as objects. 
* A function is an instance of the Object type;
* A function behaves like any other object;
* We can store functions in a variable;
* We can pass a function as an argument to another function;
* We can return a function from a function.
**Because of all these properties above we say that in JavaScript we have FIRST-CLASS FUNCTIONS. 
First 
### Passing Function as a Function
```JavaScript
var years = [1990, 1965, 1937, 2005, 2000];
function arrayCalc(arr, fn){
    var arrRes = [];
    for (var i = 0; i < arr.length; i++){
        arrRes.push(fn(arr[i]));
    }
    return arrRes;
}
//This functions returns the age
function calculateAge(el){
    return 2018 - el;
}
//This function returns if they are 18+ or not.
function isAdult(el){
    return el >= 18;
}

var ages = arrayCalc(years, calculateAge);
console.log(ages);

var listOfAdults = arrayCalc(ages, isAdult);
console.log(listOfAdults);
```
## Function Returning Function
```JavaScript
function interviewQuestion(job) {
    if (job === 'designer') {
        return function(name) {
            console.log(name + ', can you please explain what UX design is?');
        }
    } else if (job === 'teacher') {
        return function(name) {
            console.log('What subject do you teach, ' + name + '?');
        }
    } else {
        return function(name) {
            console.log('Hello ' + name + ', what do you do?');
        }
    }
}

var teacherQuestion = interviewQuestion('teacher');
var designerQuestion = interviewQuestion('designer');


teacherQuestion('Kashif');
designerQuestion('Kashif');
designerQuestion('jane');
designerQuestion('Madiha');
designerQuestion('Mike');

interviewQuestion('teacher')('Madiha');
```
## IIFE (Immediately invoked function expressions)
```JavaScript
function game() {
    var score = Math.random() * 10;
    console.log(score >= 5);
}
game();


(function () {
    var score = Math.random() * 10;
    console.log(score >= 5);
})();

//console.log(score);


(function (goodLuck) {
    var score = Math.random() * 10;
    console.log(score >= 5 - goodLuck);
})(5);
```