### References
https://dmitripavlutin.com/javascript-callback/

## When is the callback partially or fully evaluated

In the above reference where a complete explanation on callbacks is given, it is mentioned:
> The callback function is supplied as an argument to a higher-order function that invokes (“calls back”) the callback function to perform an operation...
> There are 2 types of callbacks by the way they’re invoked: synchronous and asynchronous.
> The synchronous callback is executed during the execution of the higher-order function that uses the callback.
> The asynchronous callback is executed after the execution of the higher-order function.

In any case,

> What’s important is that the higher-order function takes the full responsibility of invoking the callback and supplying it with the right arguments.

But what about the other variables used n the callback function which are not part of the function input parameters, when are they evaluated? Let's consider the following example:
```js
function Person(first, last, age, eye) {
  this.firstName = first;
  this.lastName = last;
}

function changePerson(aPerson) {
  aPerson.firstName = "?";
}

const myFather = new Person("John", "Doe");
const myMother = new Person("Jane", "Doe");

let aVector = [];
let someone = myFather;
aVector.push(() => {changePerson(someone)});
someone = myMother;

console.log(`${myFather.firstName} and ${myMother.firstName}`);
aVector[0]();
console.log(`${myFather.firstName} and ${myMother.firstName}`);
```
What would be the output?
```
John and Jane
John and ?
```
...
```js
const myFather = new Person("John", "Doe", 50, "blue");
const myMother = new Person("Jane", "Doe", 50, "blue");
const persons = [myFather,myMother];

function defineCallback1() {
  let aVector = [];
  persons.forEach((elem) => {
    let aCallback = () => {changePerson(elem)};
    aVector.push(aCallback);
  });
  return aVector;
}
```