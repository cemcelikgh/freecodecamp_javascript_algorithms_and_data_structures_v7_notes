## Basic Algorithm Scripting

An algorithm is a series of step-by-step instructions that describe how to do something.

To write an effective algorithm, it helps to break a problem down into smaller parts and think carefully about how to solve each part with code.

In this course, you'll learn the fundamentals of algorithmic thinking by writing algorithms that do everything from converting temperatures to handling complex 2D arrays.


### Convert Celsius to Fahrenheit

The formula to convert from Celsius to Fahrenheit is the temperature in Celsius times 9/5, plus 32.

You are given a variable celsius representing a temperature in Celsius. Use the variable fahrenheit already defined and assign it the Fahrenheit temperature equivalent to the given Celsius temperature. Use the formula mentioned above to help convert the Celsius temperature to Fahrenheit.

```javascript
function convertCtoF(celsius) {
  let fahrenheit = (9 / 5) * celsius + 32;
  return fahrenheit;
}

console.log(typeof convertCtoF(0));  //  number
console.log(convertCtoF(-30));  //  -22
console.log(convertCtoF(-10));  //  14
console.log(convertCtoF(0));  //  32
console.log(convertCtoF(20));  //  68
console.log(convertCtoF(30));  //  86
```


### Reverse a String

Reverse the provided string and return the reversed string.

For example, "hello" should become "olleh".

```javascript
function reverseString(str) {
  let strArr = str.split("");
  let rvrArr = strArr.reverse();
  return rvrArr.join("");
}

console.log(typeof reverseString("hello"));  //  string
console.log(reverseString("hello"));  //  olleh
console.log(reverseString("Howdy"));  //  ydwoH
console.log(reverseString("Greetings from Earth"));  //  htraE morf sgniteerG
```


### Factorialize a Number

Return the factorial of the provided integer.

If the integer is represented with the letter n, a factorial is the product of all positive integers less than or equal to n.

Factorials are often represented with the shorthand notation n!

For example: 5! = 1 * 2 * 3 * 4 * 5 = 120

Only integers greater than or equal to zero will be supplied to the function.

```javascript
function factorialize(num) {
  if (num === 0) {
    return 1;
  } else {
    let multiplication = 1;
    for(let i = num; i > 0; i--) {
      multiplication = multiplication * i;
    }
    return multiplication;
  }
}

console.log(typeof factorialize(5));  //  number
console.log(factorialize(5));  //  120
console.log(factorialize(10));  //  3628800
console.log(factorialize(20));  //  2432902008176640000
console.log(factorialize(0));  //  1
```


### Find the Longest Word in a String

Return the length of the longest word in the provided sentence.

Your response should be a number.

```javascript
function findLongestWordLength(str) {
  let dividedWordsArray = str.split(" ");
  let longestWordLength = 0;
  for(let i = 0; i < dividedWordsArray.length; i++) {
    if (dividedWordsArray[i].length > longestWordLength) {
      longestWordLength = dividedWordsArray[i].length;
    }
  }
  return longestWordLength;
}

console.log(typeof findLongestWordLength("The quick brown fox jumped over the lazy dog"));  //  number
console.log(findLongestWordLength("The quick brown fox jumped over the lazy dog"));  //  6
console.log(findLongestWordLength("May the force be with you"));  //  5
console.log(findLongestWordLength("Google do a barrel roll"));  //  6
console.log(findLongestWordLength("What is the average airspeed velocity of an unladen swallow"));  //  8
console.log(findLongestWordLength("What if we try a super-long word such as otorhinolaryngology"));  //  19
```


### Return Largest Numbers in Arrays

Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.

Remember, you can iterate through an array with a simple for loop, and access each member with array syntax arr[i].

```javascript
function largestOfFour(arr) {
  let finalArr = [];
  arr.forEach(subArr => {
    let longest;
    subArr.forEach(element => {
      if (longest === undefined) {
        longest = element
      } else if (element > longest) {
        longest = element;
      }
    })
  finalArr.push(longest);
  })
  return finalArr;
}

console.log(largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]));  //  [ 5, 27, 39, 1001 ]
console.log(largestOfFour([[13, 27, 18, 26], [4, 5, 1, 3], [32, 35, 37, 39], [1000, 1001, 857, 1]]));  //  [ 27, 5, 39, 1001 ]
console.log(largestOfFour([[4, 9, 1, 3], [13, 35, 18, 26], [32, 35, 97, 39], [1000000, 1001, 857, 1]]));  //  [ 9, 35, 97, 1000000 ]
console.log(largestOfFour([[17, 23, 25, 12], [25, 7, 34, 48], [4, -10, 18, 21], [-72, -3, -17, -10]]));  //  [ 25, 48, 21, -3 ]
```


### Confirm the Ending

Check if a string (first argument, str) ends with the given target string (second argument, target).

This challenge can be solved with the .endsWith() method, which was introduced in ES2015. But for the purpose of this challenge, we would like you to use one of the JavaScript substring methods instead.

```javascript
function confirmEnding(str, target) {
  let targetLength = target.length;
  let endingPart = str.slice(-targetLength);
  return target === endingPart;
}

console.log(confirmEnding("Bastian", "n"));  //  true
console.log(confirmEnding("Congratulation", "on"));  //  true
console.log(confirmEnding("Connor", "n"));  //  false
console.log(confirmEnding("Walking on water and developing software from a specification are easy if both are frozen", "specification"));  //  false
console.log(confirmEnding("He has to give me a new name", "name"));  //  true
console.log(confirmEnding("Open sesame", "same"));  //  true
console.log(confirmEnding("Open sesame", "sage"));  //  false
console.log(confirmEnding("Open sesame", "game"));  //  false
console.log(confirmEnding("If you want to save our world, you must hurry. We dont know how much longer we can withstand the nothing", "mountain"));  //  false
console.log(confirmEnding("Abstraction", "action"));  //  true
```


### Repeat a String Repeat a String

Repeat a given string str (first argument) for num times (second argument). Return an empty string if num is not a positive number. For the purpose of this challenge, do not use the built-in .repeat() method.

```javascript
function repeatStringNumTimes(str, num) {
  if (num < 1) {  
  return "";
  } else {
    let string = "";
    for(let i = 0; i < num; i++) {
      string = string + str;
    }
    return string;
  }
}

console.log(repeatStringNumTimes("*", 3));  //  ***
console.log(repeatStringNumTimes("abc", 3));  //  abcabcabc
console.log(repeatStringNumTimes("abc", 4));  //  abcabcabcabc
console.log(repeatStringNumTimes("abc", 1));  //  abc
console.log(repeatStringNumTimes("*", 8));  //  ********
console.log(repeatStringNumTimes("abc", -2));  //
console.log(repeatStringNumTimes("abc", 0));  //
```


### Truncate a String

Truncate a string (first argument) if it is longer than the given maximum string length (second argument). Return the truncated string with a ... ending.

```javascript
function truncateString(str, num) {
  let strLength = str.length;
  if (strLength <= num) {
    return str;
  } else {
    return str.slice(0, num) + "...";
  }
}

console.log(truncateString("A-tisket a-tasket A green and yellow basket", 8));  //  A-tisket...
console.log(truncateString("Peter Piper picked a peck of pickled peppers", 11));  //  Peter Piper...
console.log(truncateString("A-tisket a-tasket A green and yellow basket", "A-tisket a-tasket A green and yellow basket".length));  //  A-tisket a-tasket A green and yellow basket
console.log(truncateString("A-tisket a-tasket A green and yellow basket", "A-tisket a-tasket A green and yellow basket".length + 2));  //  A-tisket a-tasket A green and yellow basket
console.log(truncateString("A-", 1));  //  A...
console.log(truncateString("Absolutely Longer", 2));  //  Ab...
```


### Finders Keepers

Create a function that looks through an array arr and returns the first element in it that passes a 'truth test'. This means that given an element x, the 'truth test' is passed if func(x) is true. If no element passes the test, return undefined.

```javascript
function findElement(arr, func) {
  let num = 0;
  for(let i = 0; i < arr.length; i++) {
    num = arr[i];
    if (func(num)) {
      return num;
    }
  }
  return undefined;
}

console.log(findElement([1, 3, 5, 8, 9, 10], function(num) { return num % 2 === 0; }));  //  8
console.log(findElement([1, 3, 5, 9], function(num) { return num % 2 === 0; }));  //  undefined
```


### Boo who

Check if a value is classified as a boolean primitive. Return true or false.

Boolean primitives are true and false.

```javascript
function booWho(bool) {
  if (bool === true || bool === false) {
    return true;
  } else { return false }
}

console.log(booWho(true));  //  true
console.log(booWho(false));  //  true
console.log(booWho([1, 2, 3]));  //  false
console.log(booWho([].slice));  //  false
console.log(booWho({ "a": 1 }));  //  false
console.log(booWho(1));  //  false
console.log(booWho(NaN));  //  false
console.log(booWho("a"));  //  false
console.log(booWho("true"));  //  false
console.log(booWho("false"));  //  false
```


### Title Case a Sentence

Return the provided string with the first letter of each word capitalized. Make sure the rest of the word is in lower case.

For the purpose of this exercise, you should also capitalize connecting words like the and of.

```javascript
function titleCase(str) {
  let arrayOfWords = str.split(" ");
  let resultArr = [];
  arrayOfWords.forEach(item => {
    let word = item[0].toUpperCase();
    word += item.slice(1, item.length).toLowerCase();
    resultArr.push(word);
  })
  return resultArr.join(" ");
}

console.log(typeof titleCase("I'm a little tea pot"));  //  string
console.log(titleCase("I'm a little tea pot"));  //  I'm A Little Tea Pot
console.log(titleCase("sHoRt AnD sToUt"));  //  Short And Stout
console.log(titleCase("HERE IS MY HANDLE HERE IS MY SPOUT"));  //  Here Is My Handle Here Is My Spout
```


### Slice and Splice

You are given two arrays and an index.

Copy each element of the first array into the second array, in order.

Begin inserting elements at index n of the second array.

Return the resulting array. The input arrays should remain the same after the function runs.

```javascript
function frankenSplice(arr1, arr2, n) {
  let arrTwo = [...arr2]
  arrTwo.splice(n, 0, ...arr1);
  return arrTwo;
}

console.log(frankenSplice([1, 2, 3], [4, 5, 6], 1));  //  [ 4, 1, 2, 3, 5, 6 ]
console.log(frankenSplice([1, 2], ["a", "b"], 1));  //  [ 'a', 1, 2, 'b' ]
console.log(frankenSplice(["claw", "tentacle"], ["head", "shoulders", "knees", "toes"], 2));  //  [ 'head', 'shoulders', 'claw', 'tentacle', 'knees', 'toes' ]
console.log(frankenSplice([1, 2, 3, 4], [], 0));  //  [ 1, 2, 3, 4 ]
```


### Falsy Bouncer

Remove all falsy values from an array. Return a new array; do not mutate the original array.

Falsy values in JavaScript are false, null, 0, "", undefined, and NaN.

Hint: Try converting each value to a Boolean.

```javascript
function bouncer(arr) {
  let truthyArr = [];
  arr.forEach(item => {
    if (item) {
      truthyArr.push(item)
    }
  })
  return truthyArr;
}

console.log(bouncer([7, "ate", "", false, 9]));  //  [ 7, 'ate', 9 ]
console.log(bouncer(["a", "b", "c"]));  //  [ 'a', 'b', 'c' ]
console.log(bouncer([false, null, 0, NaN, undefined, ""]));  //  []
console.log(bouncer([null, NaN, 1, 2, undefined]));  //  [ 1, 2 ]
```


### Where do I Belong

Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number.

For example, getIndexToIns([1,2,3,4], 1.5) should return 1 because it is greater than 1 (index 0), but less than 2 (index 1).

Likewise, getIndexToIns([20,3,5], 19) should return 2 because once the array has been sorted it will look like [3,5,20] and 19 is less than 20 (index 2) and greater than 5 (index 1).

```javascript
console.log(typeof getIndexToIns([10, 20, 30, 40, 50], 35));  //  number
console.log(getIndexToIns([10, 20, 30, 40, 50], 35));  //  3
console.log(typeof getIndexToIns([10, 20, 30, 40, 50], 30));  //  number
console.log(getIndexToIns([10, 20, 30, 40, 50], 30));  //  2
console.log(typeof getIndexToIns([40, 60], 50));  //  number
console.log(getIndexToIns([40, 60], 50));  //  1
console.log(typeof getIndexToIns([3, 10, 5], 3));  //  number
console.log(getIndexToIns([3, 10, 5], 3));  //  0
console.log(typeof getIndexToIns([5, 3, 20, 3], 5));  //  number
console.log(getIndexToIns([5, 3, 20, 3], 5));  //  2
console.log(getIndexToIns([2, 20, 10], 19));  //  2
console.log(typeof getIndexToIns([2, 20, 10], 19));  //  number
console.log(getIndexToIns([2, 5, 10], 15));  //  3
console.log(typeof getIndexToIns([2, 5, 10], 15));  //  number 
console.log(typeof getIndexToIns([], 1));  //  number
console.log(getIndexToIns([], 1));  // 0
```


### Mutations

Return true if the string in the first element of the array contains all of the letters of the string in the second element of the array.

For example, ["hello", "Hello"], should return true because all of the letters in the second string are present in the first, ignoring case.

The arguments ["hello", "hey"] should return false because the string hello does not contain a y.

Lastly, ["Alien", "line"], should return true because all of the letters in line are present in Alien.

```javascript
function mutation(arr) {
  let indexZeroArr = arr[0].toLowerCase().split("");
  let indexOneArr = arr[1].toLowerCase().split("");

  let controlArray = [];

  for(let i = 0; i < indexOneArr.length; i++) {
    let bool = indexZeroArr.some(item => item === indexOneArr[i]);
    controlArray.push(bool);
  }

  return controlArray.every(item => item === true);
}

console.log(mutation(["hello", "hey"]));  //  false
console.log(mutation(["hello", "Hello"]));  //  true
console.log(mutation(["zyxwvutsrqponmlkjihgfedcba", "qrstu"]));  //  true
console.log(mutation(["Mary", "Army"]));  //  true
console.log(mutation(["Mary", "Aarmy"]));  //  true
console.log(mutation(["Alien", "line"]));  //  true
console.log(mutation(["floor", "for"]));  //  true
console.log(mutation(["hello", "neo"]));  //  false
console.log(mutation(["voodoo", "no"]));  //  false
console.log(mutation(["Tiger", "Zebra"]));  //  false
console.log(mutation(["Noel", "Ole"]));  //  true
```


### Chunky Monkey

Write a function that splits an array (first argument) into groups the length of size (second argument) and returns them as a two-dimensional array.

```javascript
function chunkArrayInGroups(arr, size) {
  
  let newArr = [];
  for(let i = 0; i < arr.length; i = i + size) {
    newArr.push(arr.slice(i, i + size));
  }

  return newArr;
}

console.log(chunkArrayInGroups(["a", "b", "c", "d"], 2));  //  [ [ 'a', 'b' ], [ 'c', 'd' ] ]
console.log(chunkArrayInGroups([0, 1, 2, 3, 4, 5], 3));  //  [ [ 0, 1, 2 ], [ 3, 4, 5 ] ]
console.log(chunkArrayInGroups([0, 1, 2, 3, 4, 5], 2));  //  [ [ 0, 1 ], [ 2, 3 ], [ 4, 5 ] ]
console.log(chunkArrayInGroups([0, 1, 2, 3, 4, 5], 4));  //  [ [ 0, 1, 2, 3 ], [ 4, 5 ] ]
console.log(chunkArrayInGroups([0, 1, 2, 3, 4, 5, 6], 3));  //  [ [ 0, 1, 2 ], [ 3, 4, 5 ], [ 6 ] ]
console.log(chunkArrayInGroups([0, 1, 2, 3, 4, 5, 6, 7, 8], 4));  //  [ [ 0, 1, 2, 3 ], [ 4, 5, 6, 7 ], [ 8 ] ]
console.log(chunkArrayInGroups([0, 1, 2, 3, 4, 5, 6, 7, 8], 2));  //  [ [ 0, 1 ], [ 2, 3 ], [ 4, 5 ], [ 6, 7 ], [ 8 ] ]
```