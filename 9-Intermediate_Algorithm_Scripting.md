## Intermediate Algorithm Scripting

Now that you know the basics of algorithmic thinking, along with OOP and Functional Programming, test your skills with the Intermediate Algorithm Scripting challenges.


### Sum All Numbers in a Range

We'll pass you an array of two numbers. Return the sum of those two numbers plus the sum of all the numbers between them. The lowest number will not always come first.

For example, sumAll([4,1]) should return 10 because sum of all the numbers between 1 and 4 (both inclusive) is 10.

```javascript
function sumAll(arr) {
  const oriArr = [...arr]
  const ordArr = oriArr[1] > oriArr[0] ? oriArr : oriArr.reverse();
  const numbersArray = [];
  for(let i = ordArr[0]; i < ordArr[1] + 1; i++) {
    numbersArray.push(i);
  }
  return numbersArray.reduce((a,b) => a + b, 0);
}

console.log(sumAll([1, 4]));  //  10
console.log(sumAll([4, 1]));  //  10
console.log(sumAll([5, 10]));  //  45
console.log(sumAll([10, 5]));  //  45
```


### Diff Two Arrays

Compare two arrays and return a new array with any items only found in one of the two given arrays, but not both. In other words, return the symmetric difference of the two arrays.

Note: You can return the array with its elements in any order.

```javascript
function diffArray(arr1, arr2) {
  const newArr = [];
  arr1.forEach(element => {
    if(arr2.every(item => item !== element)) {
      newArr.push(element);
    }
  });
  arr2.forEach(element => {
    if(arr1.every(item => item !== element)) {
      newArr.push(element);
    }
  });
  return newArr;
}

console.log(diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]));  //  [ 4 ]
console.log(diffArray(["diorite", "andesite", "grass", "dirt", "pink wool", "dead shrub"], ["diorite", "andesite", "grass", "dirt", "dead shrub"]));  //  [ 'pink wool' ]
console.log(diffArray(["andesite", "grass", "dirt", "pink wool", "dead shrub"], ["diorite", "andesite", "grass", "dirt", "dead shrub"]));  //  [ 'pink wool', 'diorite' ]
console.log(diffArray(["andesite", "grass", "dirt", "dead shrub"], ["andesite", "grass", "dirt", "dead shrub"]));  //  []
console.log(diffArray([1, "calf", 3, "piglet"], [1, "calf", 3, 4]));  //  [ 'piglet', 4 ]
console.log(diffArray([], ["snuffleupagus", "cookie monster", "elmo"]));  //  [ 'snuffleupagus', 'cookie monster', 'elmo' ]
console.log(diffArray([1, "calf", 3, "piglet"], [7, "filly"]));  //  [ 1, 'calf', 3, 'piglet', 7, 'filly' ]
```


### Seek and Destroy

You will be provided with an initial array as the first argument to the destroyer function, followed by one or more arguments. Remove all elements from the initial array that are of the same value as these arguments.

The function must accept an indeterminate number of arguments, also known as a variadic function. You can access the additional arguments by adding a rest parameter to the function definition or using the arguments object.

```javascript
function destroyer(arr, ...args) {
  return arr.filter(item => !args.includes(item));
}

console.log(destroyer([1, 2, 3, 1, 2, 3], 2, 3));  //  [ 1, 1 ]
console.log(destroyer([1, 2, 3, 5, 1, 2, 3], 2, 3));  //  [ 1, 5, 1 ]
console.log(destroyer([3, 5, 1, 2, 2], 2, 3, 5));  //  [ 1 ]
console.log(destroyer([2, 3, 2, 3], 2, 3));  //  []
console.log(destroyer(["tree", "hamburger", 53], "tree", 53));  //  [ 'hamburger' ]
console.log(destroyer(["possum", "trollo", 12, "safari", "hotdog", 92, 65, "grandma", "bugati", "trojan", "yacht"], "yacht", "possum", "trollo", "safari", "hotdog", "grandma", "bugati", "trojan"));  //  [ 12, 92, 65 ]
```


### Wherefore art thou

Make a function that looks through an array of objects (first argument) and returns an array of all objects that have matching name and value pairs (second argument). Each name and value pair of the source object has to be present in the object from the collection if it is to be included in the returned array.

For example, if the first argument is [{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }], and the second argument is { last: "Capulet" }, then you must return the third object from the array (the first argument), because it contains the name and its value, that was passed on as the second argument.

```javascript
function whatIsInAName(collection, source) {
  let sourceKeys = Object.keys(source);
  return collection.filter(object => {
    return sourceKeys.every(key => {
      return object[key] === source[key];
    });
  });
}

console.log(whatIsInAName([{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }], { last: "Capulet" }));  //  [ { first: 'Tybalt', last: 'Capulet' } ]
console.log(whatIsInAName([{ "apple": 1 }, { "apple": 1 }, { "apple": 1, "bat": 2 }], { "apple": 1 }));  //  [ { apple: 1 }, { apple: 1 }, { apple: 1, bat: 2 } ]
console.log(whatIsInAName([{ "apple": 1, "bat": 2 }, { "bat": 2 }, { "apple": 1, "bat": 2, "cookie": 2 }], { "apple": 1, "bat": 2 }) );  //  [ { apple: 1, bat: 2 }, { apple: 1, bat: 2, cookie: 2 } ]
console.log(whatIsInAName([{ "apple": 1, "bat": 2 }, { "apple": 1 }, { "apple": 1, "bat": 2, "cookie": 2 }], { "apple": 1, "cookie": 2 }));  //  [ { apple: 1, bat: 2, cookie: 2 } ]
console.log(whatIsInAName([{ "apple": 1, "bat": 2 }, { "apple": 1 }, { "apple": 1, "bat": 2, "cookie": 2 }, { "bat":2 }], { "apple": 1, "bat": 2 }));  //  [ { apple: 1, bat: 2 }, { apple: 1, bat: 2, cookie: 2 } ]
console.log(whatIsInAName([{"a": 1, "b": 2, "c": 3}], {"a": 1, "b": 9999, "c": 3}));  //  []
console.log(whatIsInAName([{"a": 1, "b": 2, "c": 3, "d": 9999}], {"a": 1, "b": 9999, "c": 3}));  //  []
```


### Spinal Tap Case

Convert a string to spinal case. Spinal case is all-lowercase-words-joined-by-dashes.

```javascript
function spinalCase(str) {
  let string = str;
  return string.replace(/([a-z])([A-Z])/g, "$1 $2")
    .replace(/\s+|_+/g, "-")
    .toLowerCase();
}

console.log(spinalCase('This Is Spinal Tap'));  //  this-is-spinal-tap
console.log(spinalCase('thisIsSpinalTap'));  //  this-is-spinal-tap
console.log(spinalCase('The_Andy_Griffith_Show'));  //  the-andy-griffith-show
console.log(spinalCase('Teletubbies say Eh-oh'));  //  teletubbies-say-eh-oh
console.log(spinalCase('AllThe-small Things'));  //  all-the-small-things
```


### Pig Latin

Pig Latin is a way of altering English Words. The rules are as follows:

- If a word begins with a consonant, take the first consonant or consonant cluster, move it to the end of the word, and add ay to it.

- If a word begins with a vowel, just add way at the end.

```javascript
function translatePigLatin(str) {
  return str
    .replace(/^[aeiou]\w*/, "$&way")
    .replace(/(^[^aeiou]+)(\w*)/, "$2$1ay");
}

console.log(translatePigLatin("consonant"));  //  onsonantcay
console.log(translatePigLatin("paragraphs"));  //  aragraphspay
console.log(translatePigLatin("glove"));  //  oveglay
console.log(translatePigLatin("algorithm"));  //  algorithmway
console.log(translatePigLatin("eight"));  //  eightway
console.log(translatePigLatin("schwartz"));  //  artzschway
console.log(translatePigLatin("rhythm"));  //  rhythmay
```


### Search and Replace

Perform a search and replace on the sentence using the arguments provided and return the new sentence.

First argument is the sentence to perform the search and replace on.

Second argument is the word that you will be replacing (before).

Third argument is what you will be replacing the second argument with (after).

Note: Preserve the case of the first character in the original word when you are replacing it. For example if you mean to replace the word Book with the word dog, it should be replaced as Dog

```javascript
function myReplace(str, before, after) {
  const wordsArray = str.split(" ");
  const finalAfter =  /^[A-Z]/.test(before)
    ? after[0].toUpperCase() + after.slice(1)
    : after[0].toLowerCase() + after.slice(1);
  return wordsArray
    .join(" ")
    .replace(before, finalAfter);
}

console.log(myReplace("A quick brown fox jumped over the lazy dog", "jumped", "leaped"));  //  A quick brown fox leaped over the lazy dog
console.log(myReplace("Let us go to the store", "store", "mall"));  //  Let us go to the mall
console.log(myReplace("He is Sleeping on the couch", "Sleeping", "sitting"));  //  He is Sitting on the couch
console.log(myReplace("I think we should look up there", "up", "Down"));  //  I think we should look down there
console.log(myReplace("This has a spellngi error", "spellngi", "spelling"));  //  This has a spelling error
console.log(myReplace("His name is Tom", "Tom", "john"));  //  His name is John
console.log(myReplace("Let us get back to more Coding", "Coding", "algorithms"));  //  Let us get back to more Algorithms
```


### DNA Pairing

Pairs of DNA strands consist of nucleobase pairs. Base pairs are represented by the characters AT and CG, which form building blocks of the DNA double helix.

The DNA strand is missing the pairing element. Write a function to match the missing base pairs for the provided DNA strand. For each character in the provided string, find the base pair character. Return the results as a 2d array.

For example, for the input GCG, return [["G", "C"], ["C","G"], ["G", "C"]]

The character and its pair are paired up in an array, and all the arrays are grouped into one encapsulating array.

```javascript
function pairElement(str) {
  const strArr = str.split("");
  const pairElementArr = [];
  strArr.forEach(element => {
    element === "A" ? pairElementArr.push(["A","T"]):
    element === "C" ? pairElementArr.push(["C","G"]):
    element === "G" ? pairElementArr.push(["G","C"]):
    pairElementArr.push(["T","A"])
  });
  return pairElementArr;
}

console.log(pairElement("GCG"));  //   [ 'G', 'C' ], [ 'C', 'G' ], [ 'G', 'C' ] ]
console.log(pairElement("ATCGA"));  //  [ [ 'A', 'T' ], [ 'T', 'A' ], [ 'C', 'G' ], [ 'G', 'C' ], [ 'A', 'T' ] ]
console.log(pairElement("TTGAG"));  //  [ [ 'T', 'A' ], [ 'T', 'A' ], [ 'G', 'C' ], [ 'A', 'T' ], [ 'G', 'C' ] ]
console.log(pairElement("CTCTA"));  //  [ [ 'C', 'G' ], [ 'T', 'A' ], [ 'C', 'G' ], [ 'T', 'A' ], [ 'A', 'T' ] ]
```


### Missing letters

Find the missing letter in the passed letter range and return it.

If all letters are present in the range, return undefined.

```javascript
function fearNotLetter(str) {
  const alphabet = ['a','b','c','d','e','f','g','h','i','j','k','l','m','n','o','p','q','r','s','t','u','v','w','x','y','z'];
  const firstLetterIndex = alphabet.indexOf(str[0]);
  let missingLetter;
  for(let j = 0; j < str.length; j++) {
    if(alphabet[firstLetterIndex + j] !== str[j]) {
      missingLetter = alphabet[firstLetterIndex + j];
      break;
    }
  }
  return missingLetter;
}

console.log(fearNotLetter("abce"));  //  d
console.log(fearNotLetter("abcdefghjklmno"));  //  i
console.log(fearNotLetter("stvwx"));  //  u
console.log(fearNotLetter("bcdf"));  //  e
console.log(fearNotLetter("abcdefghijklmnopqrstuvwxyz"));  //  undefined
```


### Sorted Union

Write a function that takes two or more arrays and returns a new array of unique values in the order of the original provided arrays.

In other words, all values present from all arrays should be included in their original order, but with no duplicates in the final array.

The unique numbers should be sorted by their original order, but the final array should not be sorted in numerical order.

Check the assertion tests for examples.

```javascript
function uniteUnique(...arr) {
  const proArr = [];
  for(let i = 0; i < arr.length; i++) {
    arr[i].forEach((num) => {
      if(proArr.indexOf(num) === -1) { proArr.push(num)}
    })
  }
  return proArr;
}

console.log(uniteUnique([1, 3, 2], [5, 2, 1, 4], [2, 1]));  //  [ 1, 3, 2, 5, 4 ]
console.log(uniteUnique([1, 2, 3], [5, 2, 1]));  //  [ 1, 2, 3, 5 ]
console.log(uniteUnique([1, 2, 3], [5, 2, 1, 4], [2, 1], [6, 7, 8]));  //  [ 1, 2, 3, 5, 4, 6, 7, 8 ]
console.log(uniteUnique([1, 3, 2], [5, 4], [5, 6]));  //  [ 1, 3, 2, 5, 4, 6 ]
console.log(uniteUnique([1, 3, 2, 3], [5, 2, 1, 4], [2, 1]));  //  [ 1, 3, 2, 5, 4 ]
```


### Convert HTML Entities

Convert the characters &, <, >, " (double quote), and ' (apostrophe), in a string to their corresponding HTML entities.

```javascript
function convertHTML(str) {
  const characters = {
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&apos;"
  }
  return str.replace(/[&<>\"']/g, char => characters[char]);
}

console.log(convertHTML("Dolce & Gabbana"));  //  Dolce & Gabbana
console.log(convertHTML("Hamburgers < Pizza < Tacos"));  //  Hamburgers < Pizza < Tacos
console.log(convertHTML("Sixty > twelve"));  //  Sixty > twelve
console.log(convertHTML('Stuff in "quotation marks"'));  //  Stuff in "quotation marks"
console.log(convertHTML("Schindler's List"));  //  Schindler's List
console.log(convertHTML("<>"));  //  <>
console.log(convertHTML("abc"));  //  abc
```


### Sum All Odd Fibonacci Numbers

Given a positive integer num, return the sum of all odd Fibonacci numbers that are less than or equal to num.

The first two numbers in the Fibonacci sequence are 0 and 1. Every additional number in the sequence is the sum of the two previous numbers. The first seven numbers of the Fibonacci sequence are 0, 1, 1, 2, 3, 5 and 8.

For example, sumFibs(10) should return 10 because all odd Fibonacci numbers less than or equal to 10 are 1, 1, 3, and 5.

```javascript
function sumFibs(num) {
  const fib = [0, 1];
  for(let i = 2; i <= num; i++) {
    let cur = fib[i - 2] + fib [i - 1];
    if(cur <= num) {
      fib.push(cur);
    } else { break }
  }
  const oddFib = fib.filter(element => element % 2 === 1);
  return oddFib.reduce((acc, cur) => acc + cur);
}

console.log(sumFibs(1));  //  1
console.log(sumFibs(1000));  //  1785
console.log(sumFibs(4000000));  //  4613732
console.log(sumFibs(4));  //  5
console.log(sumFibs(75024));  //  60696
console.log(sumFibs(75025));  //  135721
```


### Sum All Primes

A prime number is a whole number greater than 1 with exactly two divisors: 1 and itself. For example, 2 is a prime number because it is only divisible by 1 and 2. In contrast, 4 is not prime since it is divisible by 1, 2 and 4.

Rewrite sumPrimes so it returns the sum of all prime numbers that are less than or equal to num.

```javascript
function sumPrimes(num) {
  const priNum = [];
  for(let i = 2; i <= num; i++) {
    if(priNum.every(prime => i % prime !== 0)) {
      priNum.push(i);
    }
  }
  return priNum.reduce((acc, cur) => acc + cur);
}

console.log(sumPrimes(10));  //  17
console.log(sumPrimes(977));  //  73156
```


### Smallest Common Multiple

Find the smallest common multiple of the provided parameters that can be evenly divided by both, as well as by all sequential numbers in the range between these parameters.

The range will be an array of two numbers that will not necessarily be in numerical order.

For example, if given 1 and 3, find the smallest common multiple of both 1 and 3 that is also evenly divisible by all numbers between 1 and 3. The answer here would be 6.

```javascript
function smallestCommons(arr) {
  let sta;
  let end;
  if(arr[0] > arr[1]) {
    sta = arr[1];
    end = arr[0];
  } else {
    sta = arr[0];
    end = arr[1];
  };
  const posDiv = Array(end - sta +1)
    .fill(0).map((_, i) => i + sta);
  const lim = posDiv.reduce((acc, cur) => acc * cur);
  for ( let mul = end; mul <= lim; mul += end) {
    const isIt = posDiv.every(num => mul % num === 0);
    if (isIt) {return mul}
  }
}

console.log(smallestCommons([1, 5]));  //  60
console.log(smallestCommons([5, 1]));  //  60
console.log(smallestCommons([2, 10]));  //  2520
console.log(smallestCommons([1, 13]));  //  360360
console.log(smallestCommons([23, 18]));  //  6056820
```


### Drop it

Given the array arr, iterate through and remove each element starting from the first element (the 0 index) until the function func returns true when the iterated element is passed through it.

Then return the rest of the array once the condition is satisfied, otherwise, arr should be returned as an empty array.

```javascript
function dropElements(arr, func) {
  let index = arr.length;
  for (let i = 0; i < arr.length; i++) {
    if(func(arr[i]))  {
      index = i;
      break;
    }
  }
  return arr.slice(index);
}

console.log(dropElements([1, 2, 3, 4], function(n) {return n >= 3;}));  //  [ 3, 4 ]
console.log(dropElements([0, 1, 0, 1], function(n) {return n === 1;}));  //  [ 1, 0, 1 ]
console.log(dropElements([1, 2, 3], function(n) {return n > 0;}));  //  [ 1, 2, 3 ]
console.log(dropElements([1, 2, 3, 4], function(n) {return n > 5;}));  //  []
console.log(dropElements([1, 2, 3, 7, 4], function(n) {return n > 3;}));  //  [ 7, 4 ]
console.log(dropElements([1, 2, 3, 9, 2], function(n) {return n > 2;}));  //  [ 3, 9, 2 ]
```


### Steamroller

Flatten a nested array. You must account for varying levels of nesting.

```javascript
function steamrollArray(arr) {
  const array = [];
  for (let i = 0; i < arr.length; i++) {
    if(Array.isArray(arr[i])) {
      array.push(...steamrollArray(arr[i]))
    } else {
      array.push(arr[i])
    }
  }
  return array;
}

console.log(steamrollArray([1, [2], [3, [[4]]]]));  //  [ 1, 2, 3, 4 ]
console.log(steamrollArray([[["a"]], [["b"]]]));  //  [ 'a', 'b' ]
console.log(steamrollArray([1, [], [3, [[4]]]]));  //  [ 1, 3, 4 ]
console.log(steamrollArray([1, {}, [3, [[4]]]]));  //  [ 1, {}, 3, 4 ]
```


### Binary Agents

Return an English translated sentence of the passed binary string.

The binary string will be space separated.

```javascript
function binaryAgent(str) {
  return String.fromCharCode(
    ...str.split(" ").map(char => {
      return parseInt(char, 2)
    })
  )
}

console.log(binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111"));  //  Aren't bonfires fun!?
console.log(binaryAgent("01001001 00100000 01101100 01101111 01110110 01100101 00100000 01000110 01110010 01100101 01100101 01000011 01101111 01100100 01100101 01000011 01100001 01101101 01110000 00100001"));  //  I love FreeCodeCamp!
```


### Everything Be True

Check if the predicate (second argument) is truthy on all elements of a collection (first argument).

In other words, you are given an array collection of objects. The predicate pre will be an object property and you need to return true if its value is truthy. Otherwise, return false.

In JavaScript, truthy values are values that translate to true when evaluated in a Boolean context.

Remember, you can access object properties through either dot notation or [] notation.

```javascript
function truthCheck(collection, pre) {
  return collection.every(obj => obj[pre]);
}

console.log(truthCheck([{name: "Quincy", role: "Founder", isBot: false}, {name: "Naomi", role: "", isBot: false}, {name: "Camperbot", role: "Bot", isBot: true}], "isBot"));  //  false
console.log(truthCheck([{name: "Quincy", role: "Founder", isBot: false}, {name: "Naomi", role: "", isBot: false}, {name: "Camperbot", role: "Bot", isBot: true}], "name"));  //  true
console.log(truthCheck([{name: "Quincy", role: "Founder", isBot: false}, {name: "Naomi", role: "", isBot: false}, {name: "Camperbot", role: "Bot", isBot: true}], "role"));  //  false
console.log(truthCheck([{name: "Pikachu", number: 25, caught: 3}, {name: "Togepi", number: 175, caught: 1}], "number"));  //  true
console.log(truthCheck([{name: "Pikachu", number: 25, caught: 3}, {name: "Togepi", number: 175, caught: 1}, {name: "MissingNo", number: NaN, caught: 0}], "caught"));  //  false
console.log(truthCheck([{name: "Pikachu", number: 25, caught: 3}, {name: "Togepi", number: 175, caught: 1}, {name: "MissingNo", number: NaN, caught: 0}], "number"));  //  false
console.log(truthCheck([{name: "Quincy", username: "QuincyLarson"}, {name: "Naomi", username: "nhcarrigan"}, {name: "Camperbot"}], "username"));  //  false
console.log(truthCheck([{name: "freeCodeCamp", users: [{name: "Quincy"}, {name: "Naomi"}]}, {name: "Code Radio", users: [{name: "Camperbot"}]}, {name: "", users: []}], "users"));  //  true
console.log(truthCheck([{id: 1, data: {url: "https://freecodecamp.org", name: "freeCodeCamp"}}, {id: 2, data: {url: "https://coderadio.freecodecamp.org/", name: "CodeRadio"}}, {id: null, data: {}}], "data"));  //  true
console.log(truthCheck([{id: 1, data: {url: "https://freecodecamp.org", name: "freeCodeCamp"}}, {id: 2, data: {url: "https://coderadio.freecodecamp.org/", name: "CodeRadio"}}, {id: null, data: {}}], "id"));  //  false
```


### Arguments Optional

Create a function that sums two arguments together. If only one argument is provided, then return a function that expects one argument and returns the sum.

For example, addTogether(2, 3) should return 5, and addTogether(2) should return a function.

Calling this returned function with a single argument will then return the sum:
```javascript
var sumTwoAnd = addTogether(2);
```
sumTwoAnd(3) returns 5.

If either argument isn't a valid number, return undefined.

```javascript
function addTogether() {
  const [arg1, arg2] = arguments;
  if(typeof(arg1) === "number") {
    if(typeof(arg2) === "number") {
      return arg1 + arg2;
    }
    if(arguments.length === 1) {
      return arg2 => addTogether(arg1, arg2);
    }
  }
}

console.log(addTogether(2,3));  //  5
console.log(addTogether(23.4, 30));  //  53.4
console.log(addTogether("2", 3));  //  undefined
console.log(addTogether(5, undefined));  //  undefined
console.log(addTogether("https://www.youtube.com/watch?v=dQw4w9WgXcQ"));  //  undefined
console.log(addTogether(5));  //  [Function]
console.log(addTogether(5)(7));  //  12
console.log(addTogether(2)([3]));  //  undefined
console.log(addTogether(2, "3"));  //  undefined
```


### Make a Person

Fill in the object constructor with the following methods below:
```javascript
getFirstName()
getLastName()
getFullName()
setFirstName(first)
setLastName(last)
setFullName(first, last)
```
Run the tests to see the expected output for each method. These methods must be the only available means of interacting with the object. Each test will declare a new Person instance as new Person('Bob', 'Ross').

```javascript
const Person = function(first, last) {
  let name = first;
  let surname = last;
  this.getFirstName = function() {
    return name;
  };
  this.getLastName = function() {
    return surname;
  };
  this.getFullName = function() {
    return `${name} ${surname}`;
  };
  this.setFirstName = function(first) {
    return name = first;
  };
  this.setLastName = function(last) {
    return surname = last;
  };
  this.setFullName = function(first, last) {
    this.setFirstName(first);
    this.setLastName(last);
    return this.getFullName();
  };
};

const bob = new Person("Bob", "Ross");

console.log(Object.keys(bob).length);  //  6
console.log(bob["firstName"]);  //  undefined
console.log(bob["lastName"]);  //  undefined
console.log(bob.getFirstName());  //  Bob
console.log(bob.getLastName());  //  Ross
console.log(bob.getFullName());  //  Bob Ross
bob.setFirstName('Haskell');
console.log(bob.getFullName());  //  Haskell Ross
bob.setLastName('Curry');
console.log(bob.getLastName());  //  Curry
bob.setFullName('Emily Martinez', 'de la Rosa');
console.log(bob.getFullName());  //  Emily Martinez de la Rosa
console.log(bob.getFirstName());  //  Emily Martinez
console.log(bob.getLastName());  //  de la Rosa
```


### Map the Debris

According to Kepler's Third Law, the orbital period T of two point masses orbiting each other in a circular or elliptic orbit is:

> T = 2π√(a³/μ)

  * a is the orbit's semi-major axis
  * μ=GM is the standard gravitational parameter
  * G is the gravitational constant,
  * M is the mass of the more massive body.

Return a new array that transforms the elements' average altitude into their orbital periods (in seconds).

The array will contain objects in the format {name: 'name', avgAlt: avgAlt}.

The values should be rounded to the nearest whole number. The body being orbited is Earth.

The radius of the earth is 6367.4447 kilometers, and the GM value of earth is 398600.4418 km³s⁻².

```javascript
function orbitalPeriod(arr) {
  const array = [];
  const GM = 398600.4418;
  const earthRadius = 6367.4447;
  arr.forEach(satellite => {
    const obj = {};
    obj.name = satellite.name;
    obj.orbitalPeriod = Math.round(2 * Math.PI
      * Math.sqrt(
        Math.pow(satellite.avgAlt + earthRadius, 3)
        / GM
    ))
    array.push(obj);
  })
  return array;
}

console.log(orbitalPeriod([{name : "sputnik", avgAlt : 35873.5553}]));  //  [ { name: 'sputnik', orbitalPeriod: 86400 } ]
console.log(orbitalPeriod([{name: "iss", avgAlt: 413.6}, {name: "hubble", avgAlt: 556.7}, {name: "moon", avgAlt: 378632.553}]));
/*
[
  { name: 'iss', orbitalPeriod: 5557 },
  { name: 'hubble', orbitalPeriod: 5734 },
  { name: 'moon', orbitalPeriod: 2377399 }
]
*/
```