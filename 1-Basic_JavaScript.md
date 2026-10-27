## Basic JavaScript


### Comment Your JavaScript Code

Comments are lines of code that JavaScript will intentionally ignore. Comments are a great way to leave notes to yourself and to other people who will later need to figure out what that code does.

There are two ways to write comments in JavaScript:

```javascript
// This is an in-line comment.

/* This is a
multi-line comment */
```


### Declare JavaScript Variables

In computer science, data is anything that is meaningful to the computer. JavaScript provides eight different data types which are undefined, null, boolean, string, symbol, bigint, number, and object.

For example, computers distinguish between numbers, such as the number 12, and strings, such as "12", "dog", or "123 cats", which are collections of characters. Computers can perform mathematical operations on a number, but not on a string.

Variables allow computers to store and manipulate data in a dynamic fashion. They do this by using a "label" to point to the data rather than using the data itself. Any of the eight data types may be stored in a variable.

Variables are similar to the x and y variables you use in mathematics, which means they're a simple name to represent the data we want to refer to. Computer variables differ from mathematical variables in that they can store different values at different times.

We tell JavaScript to create or declare a variable by putting the keyword var in front of it, like so:
```javascript
var ourName;
```
creates a variable called ourName. In JavaScript we end statements with semicolons. Variable names can be made up of numbers, letters, and $ or _, but may not contain spaces or start with a number.

```javascript
var myName;
```


### Storing Values with the Assignment Operator

In JavaScript, you can store a value in a variable with the assignment operator (=).
```javascript
myVariable = 5;
```
This assigns the Number value 5 to myVariable.

If there are any calculations to the right of the = operator, those are performed before the value is assigned to the variable on the left of the operator.
```javascript
var myVar;
myVar = 5;
```
First, this code creates a variable named myVar. Then, the code assigns 5 to myVar. Now, if myVar appears again in the code, the program will treat it as if it is 5.

```javascript
var a;
a = 7;
```


### Assigning the Value of One Variable to Another

After a value is assigned to a variable using the assignment operator, you can assign the value of that variable to another variable using the assignment operator.
```javascript
var myVar;
myVar = 5;
var myNum;
myNum = myVar;
```
The above declares a myVar variable with no value, then assigns it the value 5. Next, a variable named myNum is declared with no value. Then, the contents of myVar (which is 5) is assigned to the variable myNum. Now, myNum also has the value of 5.

```javascript
var a;
a = 7;
var b;
b = a;
```


### Initializing Variables with the Assignment Operator

It is common to initialize a variable to an initial value in the same line as it is declared.
```javascript
var myVar = 0;
```
Creates a new variable called myVar and assigns it an initial value of 0.

```javascript
var a = 9;
```


### Declare String Variables

Previously you used the following code to declare a variable:

var myName;

But you can also declare a string variable like this:
```javascript
var myName = "your name";
```
"your name" is called a string literal. A string literal, or string, is a series of zero or more characters enclosed in single or double quotes.

```javascript
var myFirstName = "Cem";
var myLastName = "ÇELİK";
```

### Understanding Uninitialized Variables

When JavaScript variables are declared, they have an initial value of undefined. If you do a mathematical operation on an undefined variable your result will be NaN which means "Not a Number". If you concatenate a string with an undefined variable, you will get a string of undefined.

```javascript
var a = 5;
var b = 10;
var c = "I am a";

a = a + 1;
b = b + 5;
c = c + " String!";
```


### Understanding Case Sensitivity in Variables

In JavaScript all variables and function names are case sensitive. This means that capitalization matters.

MYVAR is not the same as MyVar nor myvar. It is possible to have multiple distinct variables with the same name but different casing. It is strongly recommended that for the sake of clarity, you do not use this language feature.

Best Practice

Write variable names in JavaScript in camelCase. In camelCase, multi-word variable names have the first word in lowercase and the first letter of each subsequent word is capitalized.

Examples:
```javascript
var someVariable;
var anotherVariableName;
var thisVariableNameIsSoLong;
```

```javascript
Variable declarations
var studlyCapVar;
var properCamelCase;
var titleCaseOver;

Variable assignments
studlyCapVar = 10;
properCamelCase = "A String";
titleCaseOver = 9000;
```


### Explore Differences Between the var and let Keywords

One of the biggest problems with declaring variables with the var keyword is that you can easily overwrite variable declarations:
```javascript
var camper = "James";
var camper = "David";
console.log(camper);
```
In the code above, the camper variable is originally declared as James, and is then overridden to be David. The console then displays the string David.

In a small application, you might not run into this type of problem. But as your codebase becomes larger, you might accidentally overwrite a variable that you did not intend to. Because this behavior does not throw an error, searching for and fixing bugs becomes more difficult.

A keyword called let was introduced in ES6, a major update to JavaScript, to solve this potential issue with the var keyword. You'll learn about other ES6 features in later challenges.

If you replace var with let in the code above, it results in an error:
```javascript
let camper = "James";
let camper = "David";
```
The error can be seen in your browser console.

So unlike var, when you use let, a variable with the same name can only be declared once.

```javascript
let catName = "Oliver";
let catSound = "Meow!";
```


### Declare a Read-Only Variable with the const Keyword

The keyword let is not the only new way to declare variables. In ES6, you can also declare variables using the const keyword.

const has all the awesome features that let has, with the added bonus that variables declared using const are read-only. They are a constant value, which means that once a variable is assigned with const, it cannot be reassigned:
```javascript
const FAV_PET = "Cats";
FAV_PET = "Dogs";
```
The console will display an error due to reassigning the value of FAV_PET.

You should always name variables you don't want to reassign using the const keyword. This helps when you accidentally attempt to reassign a variable that is meant to stay constant.

Note: It is common for developers to use uppercase variable identifiers for immutable values and lowercase or camelCase for mutable values (objects and arrays). You will learn more about objects, arrays, and immutable and mutable values in later challenges. Also in later challenges, you will see examples of uppercase, lowercase, or camelCase variable identifiers.

```javascript
const FCC = "freeCodeCamp";
let fact = "is cool!";
fact = "is awesome!";
console.log(FCC, fact);  //  freeCodeCamp is awesome!
```


### Add Two Numbers with JavaScript

Number is a data type in JavaScript which represents numeric data.

Now let's try to add two numbers using JavaScript.

JavaScript uses the + symbol as an addition operator when placed between two numbers.

Example:
```javascript
const myVar = 5 + 10;
```
myVar now has the value 15.

```javascript
const sum = 10 + 10;

console.log(sum);  //  20
```


### Subtract One Number from Another with JavaScript

We can also subtract one number from another.

JavaScript uses the - symbol for subtraction.

Example
```javascript
const myVar = 12 - 6;
```
myVar would have the value 6.

```javascript
const difference = 45 - 33;

console.log(difference);  //  12
```


### Multiply Two Numbers with JavaScript

We can also multiply one number by another.

JavaScript uses the * symbol for multiplication of two numbers.

Example
```javascript
const myVar = 13 * 13;
```
myVar would have the value 169.

```javascript
const product = 8 * 10;

console.log(product);  //  80
```


### Divide One Number by Another with JavaScript

We can also divide one number by another.

JavaScript uses the / symbol for division.

Example
```javascript
const myVar = 16 / 2;
```
myVar now has the value 8.

```javascript
const quotient = 66 / 33;

console.log(quotient);  //  2
```


### Increment a Number with JavaScript

You can easily increment or add one to a variable with the ++ operator.
```javascript
i++;
```
is the equivalent of
```javascript
i = i + 1;
```
Note: The entire line becomes i++;, eliminating the need for the equal sign.

```javascript
let myVar = 11;
myVar++;

console.log(myVar);  //  12
```

### Decrement a Number with JavaScript

You can easily decrement or decrease a variable by one with the -- operator.
```javascript
i--;
```
is the equivalent of
```javascript
i = i - 1;
```
Note: The entire line becomes i--;, eliminating the need for the equal sign.

```javascript
let myVar = 11;
myVar--;

console.log(myVar);  //  10
```


### Create Decimal Numbers with JavaScript

We can store decimal numbers in variables too. Decimal numbers are sometimes referred to as floating point numbers or floats.

Note: when you compute numbers, they are computed with finite precision. Operations using floating points may lead to different results than the desired outcome.

```javascript
const ourDecimal = 5.7;
const myDecimal = 0.8;
```


### Multiply Two Decimals with JavaScript

In JavaScript, you can also perform calculations with decimal numbers, just like whole numbers.

Let's multiply two decimals together to get their product.

```javascript
const product = 2.0 * 2.5;

console.log(product);  //  5
```


### Divide One Decimal by Another with JavaScript

Now let's divide one decimal by another.

```javascript
const quotient = 4.4 / 2.0;

console.log(quotient);  //  2.2
```


### Finding a Remainder in JavaScript

The remainder operator % gives the remainder of the division of two numbers.

Example

5 % 2 = 1

5 / 2 = 2 remainder 1

2 * 2 = 4

5 - 4 = 1

Usage
In mathematics, a number can be checked to be even or odd by checking the remainder of the division of the number by 2. Even numbers have a remainder of 0, while odd numbers a remainder of 1.

17 % 2 = 1

48 % 2 = 0

Note: The remainder operator is sometimes incorrectly referred to as the modulus operator. It is very similar to modulus, but does not work properly with negative numbers.

```javascript
const remainder = 11 % 3;

console.log(remainder);  //  2
```


### Compound Assignment With Augmented Addition

In programming, it is common to use assignments to modify the contents of a variable. Remember that everything to the right of the equals sign is evaluated first, so we can say:
```javascript
myVar = myVar + 5;
```
to add 5 to myVar. Since this is such a common pattern, there are operators which do both a mathematical operation and assignment in one step.

One such operator is the += operator.
```javascript
let myVar = 1;
myVar += 5;
console.log(myVar);
```
6 would be displayed in the console.

```javascript
let a = 3;
let b = 17;
let c = 12;

a += 12;
b += 9;
c += 7;

console.log(a);  //  15
console.log(b);  //  26
console.log(c);  //  19
```


### Compound Assignment With Augmented Subtraction

Like the += operator, -= subtracts a number from a variable.
```javascript
myVar = myVar - 5;
```
will subtract 5 from myVar. This can be rewritten as:
```javascript
myVar -= 5;
```

```javascript
let a = 11;
let b = 9;
let c = 3;

a -= 6;
b -= 15;
c -= 1;

console.log(a);  //  5
console.log(b);  //  -6
console.log(c);  //  2
```


### Compound Assignment With Augmented Multiplication

The *= operator multiplies a variable by a number.
```javascript
myVar = myVar * 5;
```
will multiply myVar by 5. This can be rewritten as:
```javascript
myVar *= 5;
```

```javascript
let a = 5;
let b = 12;
let c = 4.6;

a *= 5;
b *= 3;
c *= 10;

console.log(a);  //  25
console.log(b);  //  36
console.log(c);  //  46
```


### Compound Assignment With Augmented Division

The /= operator divides a variable by another number.
```javascript
myVar = myVar / 5;
```
Will divide myVar by 5. This can be rewritten as:
```javascript
myVar /= 5;
```

```javascript
let a = 48;
let b = 108;
let c = 33;

a /= 12;
b /= 4;
c /= 11;

console.log(a);  //  4
console.log(b);  //  27
console.log(c);  //  3
```


### Escaping Literal Quotes in Strings

When you are defining a string you must start and end with a single or double quote. What happens when you need a literal quote: " or ' inside of your string?

In JavaScript, you can escape a quote from considering it as an end of string quote by placing a backslash (\\) in front of the quote.
```javascript
const sampleStr = "Alan said, \"Peter is learning JavaScript\".";
```
This signals to JavaScript that the following quote is not the end of the string, but should instead appear inside the string. So if you were to print this to the console, you would get:

Alan said, "Peter is learning JavaScript".

```javascript
const myStr = "I am a \"double quoted\" string inside \"double quotes\".";

console.log(myStr);  //  I am a "double quoted" string inside "double quotes".
```


### Quoting Strings with Single Quotes

String values in JavaScript may be written with single or double quotes, as long as you start and end with the same type of quote. Unlike some other programming languages, single and double quotes work the same in JavaScript.
```javascript
const doubleQuoteStr = "This is a string"; 
const singleQuoteStr = 'This is also a string';
```
The reason why you might want to use one type of quote over the other is if you want to use both in a string. This might happen if you want to save a conversation in a string and have the conversation in quotes. Another use for it would be saving an `<a>` tag with various attributes in quotes, all within a string.
```javascript
const conversation = 'Finn exclaims to Jake, "Algebraic!"';
```
However, this becomes a problem if you need to use the outermost quotes within it. Remember, a string has the same kind of quote at the beginning and end. But if you have that same quote somewhere in the middle, the string will stop early and throw an error.
```javascript
const goodStr = 'Jake asks Finn, "Hey, let\'s go on an adventure?"'; 
const badStr = 'Finn responds, "Let's go!"';
```
Here badStr will throw an error.

In the goodStr above, you can use both quotes safely by using the backslash \ as an escape character.

Note: The backslash \ should not be confused with the forward slash /. They do not do the same thing.

```javascript
const myStr = '<a href="http://www.example.com" target="_blank">Link</a>';

console.log(myStr);  //  <a href="http://www.example.com" target="_blank">Link</a>
```


### Escape Sequences in Strings

Quotes are not the only characters that can be escaped inside a string. Escape sequences allow you to use characters you may not otherwise be able to use in a string.
```javascript
//  Code    Output

//  \'      single quote
//  \"      double quote
//  \\      backslash
//  \n      newline
//  \t      tab
//  \r      carriage return
//  \b      backspace
//  \f      form feed
```
Note that the backslash itself must be escaped in order to display as a backslash.

```javascript
const myStr = "FirstLine\n\t\\SecondLine\nThirdLine";

console.log(myStr);
/*
FirstLine
	\SecondLine
ThirdLine 
*/
```


### Concatenating Strings with Plus Operator

In JavaScript, when the + operator is used with a String value, it is called the concatenation operator. You can build a new string out of other strings by concatenating them together.

Example
```javascript
'My name is Alan,' + ' I concatenate.'
```
Note: Watch out for spaces. Concatenation does not add spaces between concatenated strings, so you'll need to add them yourself.

Example:
```javascript
const ourStr = "I come first. " + "I come second.";
```
The string I come first. I come second. would be displayed in the console.

```javascript
const myStr = "This is the start." + " This is the end.";

console.log(myStr);  //  This is the start. This is the end.
```


### Concatenating Strings with the Plus Equals Operator

We can also use the += operator to concatenate a string onto the end of an existing string variable. This can be very helpful to break a long string over several lines.

Note: Watch out for spaces. Concatenation does not add spaces between concatenated strings, so you'll need to add them yourself.

Example:
```javascript
let ourStr = "I come first. ";
ourStr += "I come second.";
```
ourStr now has a value of the string I come first. I come second..

```javascript
let myStr = "This is the first sentence. ";
myStr += "This is the second sentence.";

console.log(myStr);  //  This is the first sentence. This is the second sentence.
```


### Constructing Strings with Variables

Sometimes you will need to build a string. By using the concatenation operator (+), you can insert one or more variables into a string you're building.

Example:
```javascript
const ourName = "freeCodeCamp";
const ourStr = "Hello, our name is " + ourName + ", how are you?";
```
ourStr would have a value of the string Hello, our name is freeCodeCamp, how are you?.

```javascript
const myName = "Cem";
const myStr = "My name is " + myName + " and I am Well";

console.log(myStr);  //  My name is Cem and I am Well
```


### Appending Variables to Strings

Just as we can build a string over multiple lines out of string literals, we can also append variables to a string using the plus equals (+=) operator.

Example:
```javascript
const anAdjective = "awesome!";
let ourStr = "freeCodeCamp is ";
ourStr += anAdjective;
```
ourStr would have the value freeCodeCamp is awesome!.

```javascript
const someAdjective = "fun.";
let myStr = "Learning to code is ";
myStr += someAdjective;

console.log(myStr);  //  Learning to code is fun.
```


### Find the Length of a String

You can find the length of a String value by writing .length after the string variable or string literal.
```javascript
console.log("Alan Peter".length);
```
The value 10 would be displayed in the console. Note that the space character between "Alan" and "Peter" is also counted.

For example, if we created a variable const firstName = "Ada", we could find out how long the string Ada is by using the firstName.length property.

Use the .length property to set lastNameLength to the number of characters in lastName.

```javascript
let lastNameLength = 0;
const lastName = "Lovelace";

lastNameLength = lastName.length;

console.log(lastNameLength);  //  8
```


### Use Bracket Notation to Find the First Character in a String

Bracket notation is a way to get a character at a specific index within a string.

Most modern programming languages, like JavaScript, don't start counting at 1 like humans do. They start at 0. This is referred to as Zero-based indexing.

For example, the character at index 0 in the word Charles is C. So if const firstName = "Charles", you can get the value of the first letter of the string by using firstName[0].

Example:
```javascript
const firstName = "Charles";
const firstLetter = firstName[0];
```
firstLetter would have a value of the string C.

```javascript
let firstLetterOfLastName = "";
const lastName = "Lovelace";

firstLetterOfLastName = lastName[0];

console.log(firstLetterOfLastName);  //  L
```


### Understand String Immutability

In JavaScript, String values are immutable, which means that they cannot be altered once created.

For example, the following code will produce an error because the letter B in the string Bob cannot be changed to the letter J:
```javascript
let myStr = "Bob";
myStr[0] = "J";
```
Note that this does not mean that myStr could not be re-assigned. The only way to change myStr would be to assign it with a new value, like this:
```javascript
let myStr = "Bob";
myStr = "Job";
```

```javascript
let myStr = "Jello World";

myStr = "Hello World";

console.log(myStr);  //  Hello World
```


### Use Bracket Notation to Find the Nth Character in a String

You can also use bracket notation to get the character at other positions within a string.

Remember that computers start counting at 0, so the first character is actually the zeroth character.

Example:
```javascript
const firstName = "Ada";
const secondLetterOfFirstName = firstName[1];
```
secondLetterOfFirstName would have a value of the string d.

```javascript
const lastName = "Lovelace";

const thirdLetterOfLastName = lastName[2];

console.log(thirdLetterOfLastName);  //  v
```


### Use Bracket Notation to Find the Last Character in a String

In order to get the last letter of a string, you can subtract one from the string's length.

For example, if const firstName = "Ada", you can get the value of the last letter of the string by using firstName[firstName.length - 1].

Example:
```javascript
const firstName = "Ada";
const lastLetter = firstName[firstName.length - 1];
```
lastLetter would have a value of the string a.

```javascript
const lastName = "Lovelace";

const lastLetterOfLastName = lastName[lastName.length - 1];

console.log(lastLetterOfLastName);  //  e
```


### Use Bracket Notation to Find the Nth-to-Last Character in a String

You can use the same principle we just used to retrieve the last character in a string to retrieve the Nth-to-last character.

For example, you can get the value of the third-to-last letter of the const firstName = "Augusta" string by using firstName[firstName.length - 3]

Example:
```javascript
const firstName = "Augusta";
const thirdToLastLetter = firstName[firstName.length - 3];
```
thirdToLastLetter would have a value of the string s.

```javascript
const lastName = "Lovelace";

const secondToLastLetterOfLastName = lastName[lastName.length - 2];

console.log(secondToLastLetterOfLastName);  //  c
```


### Word Blanks

You are provided sentences with some missing words, like nouns, verbs, adjectives and adverbs. You then fill in the missing pieces with words of your choice in a way that the completed sentence makes sense.

Consider this sentence:

It was really ____, and we ____ ourselves ____.

This sentence has three missing pieces- an adjective, a verb and an adverb, and we can add words of our choice to complete it. We can then assign the completed sentence to a variable as follows:

const sentence = "It was really " + "hot" + ", and we " + "laughed" + " ourselves " + "silly" + ".";

```javascript
const myNoun = "dog";
const myAdjective = "big";
const myVerb = "ran";
const myAdverb = "quickly";

const wordBlanks = "The " + myAdjective + " " + myNoun + " " + myVerb + " " + myAdverb + ".";

console.log(wordBlanks);  //  The big dog ran quickly.
```


### Store Multiple Values in one Variable using JavaScript Arrays

With JavaScript array variables, we can store several pieces of data in one place.

You start an array declaration with an opening square bracket, end it with a closing square bracket, and put a comma between each entry, like this:
```javascript
const sandwich = ["peanut butter", "jelly", "bread"];
```

```javascript
const myArray = ["zero", 0];
```


### Nest one Array within Another Array

You can also nest arrays within other arrays, like below:
```javascript
const teams = [["Bulls", 23], ["White Sox", 45]];
```
This is also called a multi-dimensional array.

```javascript
const myArray = [["A", "z"], [0, 9]];
```


### Access Array Data with Indexes

We can access the data inside arrays using indexes.

Array indexes are written in the same bracket notation that strings use, except that instead of specifying a character, they are specifying an entry in the array. Like strings, arrays use zero-based indexing, so the first element in an array has an index of 0.

Example
```javascript
const array = [50, 60, 70];
console.log(array[0]);
const data = array[1];
```
The console.log(array[0]) prints 50, and data has the value 60.

```javascript
const myArray = [50, 60, 70];

const myData = myArray[0];

console.log(myData);  //   50
```


### Modify Array Data With Indexes

Unlike strings, the entries of arrays are mutable and can be changed freely, even if the array was declared with const.

Example
```javascript
const ourArray = [50, 40, 30];
ourArray[0] = 15;
```
ourArray now has the value [15, 40, 30].

Note: There shouldn't be any spaces between the array name and the square brackets, like array [0]. Although JavaScript is able to process this correctly, this may confuse other programmers reading your code.

```javascript
const myArray = [18, 64, 99];

myArray[0] = 45;

console.log(myArray);  //  [45, 64, 99]
```


### Access Multi-Dimensional Arrays With Indexes
One way to think of a multi-dimensional array, is as an array of arrays. When you use brackets to access your array, the first set of brackets refers to the entries in the outermost (the first level) array, and each additional pair of brackets refers to the next level of entries inside.

Example
```javascript
const arr = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
  [[10, 11, 12], 13, 14]
];

const subarray = arr[3];
const nestedSubarray = arr[3][0];
const element = arr[3][0][1];
```
In this example, subarray has the value [[10, 11, 12], 13, 14], nestedSubarray has the value [10, 11, 12], and element has the value 11 .

Note: There shouldn't be any spaces between the array name and the square brackets, like array [0][0] and even this array [0] [0] is not allowed. Although JavaScript is able to process this correctly, this may confuse other programmers reading your code.

```javascript
const myArray = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9],
  [[10, 11, 12], 13, 14],
];

const myData = myArray[2][1];

console.log(myData);  //  8
```


### Manipulate Arrays With push Method

An easy way to append data to the end of an array is via the push() function.

.push() takes one or more parameters and "pushes" them onto the end of the array.

Examples:
```javascript
const arr1 = [1, 2, 3];
arr1.push(4);

const arr2 = ["Stimpson", "J", "cat"];
arr2.push(["happy", "joy"]);
```
arr1 now has the value [1, 2, 3, 4] and arr2 has the value ["Stimpson", "J", "cat", ["happy", "joy"]].

```javascript
const myArray = [["John", 23], ["cat", 2]];

myArray.push(["dog", 3]);

console.log(myArray);  //  [ [ 'John', 23 ], [ 'cat', 2 ], [ 'dog', 3 ] ]
```


### Manipulate Arrays With pop Method

Another way to change the data in an array is with the .pop() function.

.pop() is used to pop a value off of the end of an array. We can store this popped off value by assigning it to a variable. In other words, .pop() removes the last element from an array and returns that element.

Any type of entry can be popped off of an array - numbers, strings, even nested arrays.
```javascript
const threeArr = [1, 4, 6];
const oneDown = threeArr.pop();
console.log(oneDown);
console.log(threeArr);
```
The first console.log will display the value 6, and the second will display the value [1, 4].

```javascript
const myArray = [["John", 23], ["cat", 2]];

const removedFromMyArray = myArray.pop();

console.log(myArray);  //  [[ 'John', 23 ]]
console.log(removedFromMyArray);  //  ['cat', 2]
```


### Manipulate Arrays With shift Method

pop() always removes the last element of an array. What if you want to remove the first?

That's where .shift() comes in. It works just like .pop(), except it removes the first element instead of the last.

Example:
```javascript
const ourArray = ["Stimpson", "J", ["cat"]];
const removedFromOurArray = ourArray.shift();
```
removedFromOurArray would have a value of the string Stimpson, and ourArray would have ["J", ["cat"]].

```javascript
const myArray = [["John", 23], ["dog", 3]];

const removedFromMyArray = myArray.shift();

console.log(myArray);  //  [[ 'dog', 3 ]]
console.log(removedFromMyArray);  //  ['John', 23]
```


### Manipulate Arrays With unshift Method

Not only can you shift elements off of the beginning of an array, you can also unshift elements to the beginning of an array i.e. add elements in front of the array.

.unshift() works exactly like .push(), but instead of adding the element at the end of the array, unshift() adds the element at the beginning of the array.

Example:
```javascript
const ourArray = ["Stimpson", "J", "cat"];
ourArray.shift();
ourArray.unshift("Happy");
```
After the shift, ourArray would have the value ["J", "cat"]. After the unshift, ourArray would have the value ["Happy", "J", "cat"].

```javascript
const myArray = [["John", 23], ["dog", 3]];
myArray.shift();

myArray.unshift(["Paul", 35]);

console.log(myArray);  //  [['Paul', 35], ['dog', 3]]
```


### Shopping List

Create a shopping list in the variable myList. The list should be a multi-dimensional array containing several sub-arrays.

The first element in each sub-array should contain a string with the name of the item. The second element should be a number representing the quantity i.e.
```javascript
["Chocolate Bar", 15]
```
There should be at least 5 sub-arrays in the list.

```javascript
const myList = [["Water", 0], ["Bread", 1], ["Meat", 3], ["Vegetable", 4], ["Spice", 4]];
```


### Write Reusable JavaScript with Functions

In JavaScript, we can divide up our code into reusable parts called functions.

Here's an example of a function:
```javascript
function functionName() {
  console.log("Hello World");
}
```
You can call or invoke this function by using its name followed by parentheses, like this: functionName(); Each time the function is called it will print out the message Hello World on the dev console. All of the code between the curly braces will be executed every time the function is called.

```javascript
function reusableFunction() {
  console.log("Hi World");
}

reusableFunction();  //  Hi World
```


### Passing Values to Functions with Arguments

Parameters are variables that act as placeholders for the values that are to be input to a function when it is called. When a function is defined, it is typically defined along with one or more parameters. The actual values that are input (or "passed") into a function when it is called are known as arguments.

Here is a function with two parameters, param1 and param2:
```javascript
function testFun(param1, param2) {
  console.log(param1, param2);
}
```
Then we can call testFun like this: testFun("Hello", "World");. We have passed two string arguments, Hello and World. Inside the function, param1 will equal the string Hello and param2 will equal the string World. Note that you could call testFun again with different arguments and the parameters would take on the value of the new arguments.

```javascript
function functionWithArgs(arg1, arg2) {
  console.log(arg1 + arg2);
}

functionWithArgs(2, 3);  //  5
```


### Return a Value from a Function with Return

We can pass values into a function with arguments. You can use a return statement to send a value back out of a function.

Example
```javascript
function plusThree(num) {
  return num + 3;
}

const answer = plusThree(5);
```
answer has the value 8.

plusThree takes an argument for num and returns a value equal to num + 3.

```javascript
function timesFive(num) {
  return num * 5;
}

const answer = timesFive(3);

console.log(answer);  //  15
```


### Global Scope and Functions

In JavaScript, scope refers to the visibility of variables. Variables which are defined outside of a function block have Global scope. This means, they can be seen everywhere in your JavaScript code.

Variables which are declared without the let or const keywords are automatically created in the global scope. This can create unintended consequences elsewhere in your code or when running a function again. You should always declare your variables with let or const.

```javascript
let myGlobal = 10;

function fun1() {
  oopsGlobal = 5;
}
```


### Local Scope and Functions

Variables which are declared within a function, as well as the function parameters, have local scope. That means they are only visible within that function.

Here is a function myTest with a local variable called loc.
```javascript
function myTest() {
  const loc = "foo";
  console.log(loc);
}

myTest();
console.log(loc);
```
The myTest() function call will display the string foo in the console. The console.log(loc) line (outside of the myTest function) will throw an error, as loc is not defined outside of the function.

```javascript
function myLocalScope() {
  let myVar = "f00";
  console.log('inside myLocalScope', myVar);
}

myLocalScope();  //  inside myLocalScope f00

// myVar is not defined outside of myLocalScope
// console.log('outside myLocalScope', myVar);  //  ReferenceError: myVar is not defined
```


### Global vs. Local Scope in Functions

It is possible to have both local and global variables with the same name. When you do this, the local variable takes precedence over the global variable.

In this example:
```javascript
const someVar = "Hat";

function myFun() {
  const someVar = "Head";
  return someVar;
}
```
The function myFun will return the string Head because the local version of the variable is present.

```javascript
const outerWear = "T-Shirt";

function myOutfit() {
  const outerWear = "sweater";
  return outerWear;
}

myOutfit();

console.log(myOutfit());  //  sweater
```


### Understanding Undefined Value returned from a Function

A function can include the return statement but it does not have to. In the case that the function doesn't have a return statement, when you call it, the function processes the inner code but the returned value is undefined.

Example
```javascript
let sum = 0;

function addSum(num) {
  sum = sum + num;
}

addSum(3);
```
addSum is a function without a return statement. The function will change the global sum variable but the returned value of the function is undefined.

```javascript
let sum = 0;

function addThree() {
  sum = sum + 3;
}

function addFive() {
  sum += 5;
}

addThree();
addFive();

console.log(sum);  //  8
console.log(addThree());  //  undefined
```


### Assignment with a Returned Value

If you'll recall from our discussion about Storing Values with the Assignment Operator, everything to the right of the equal sign is resolved before the value is assigned. This means we can take the return value of a function and assign it to a variable.

Assume we have defined a function sum which adds two numbers together.
```javascript
ourSum = sum(5, 12);
```
Calling the sum function with the arguments of 5 and 12 produces a return value of 17. This return value is assigned to the ourSum variable.

```javascript
let processed = 0;

function processArg(num) {
  return (num + 3) / 5;
}

processed = processArg(7);

console.log(processed);  //  2
```


### Stand in Line

In Computer Science a queue is an abstract Data Structure where items are kept in order. New items can be added at the back of the queue and old items are taken off from the front of the queue.

```javascript
function nextInLine(arr, item) {
  arr.push(item);
  item = arr.shift();
  return item;
}

let testArr = [1, 2, 3, 4, 5];

// Display code
console.log("Before: " + JSON.stringify(testArr));  //  "Before: [1,2,3,4,5]"
console.log(nextInLine(testArr, 6));  //  1
console.log("After: " + JSON.stringify(testArr));  //  "After: [2,3,4,5,6]"
```


### Understanding Boolean Values

Another data type is the Boolean. Booleans may only be one of two values: true or false. They are basically little on-off switches, where true is on and false is off. These two states are mutually exclusive.

Note: Boolean values are never written with quotes. The strings "true" and "false" are not Boolean and have no special meaning in JavaScript.

```javascript
function welcomeToBooleans() {
  return true;
}

console.log(welcomeToBooleans());  //  true
```


### Use Conditional Logic with If Statements

if statements are used to make decisions in code. The keyword if tells JavaScript to execute the code in the curly braces under certain conditions, defined in the parentheses. These conditions are known as Boolean conditions and they may only be true or false.

When the condition evaluates to true, the program executes the statement inside the curly braces. When the Boolean condition evaluates to false, the statement inside the curly braces will not execute.

Pseudocode

>    if (condition is true) {
<br>
>      statement is executed
<br>
>    }

Example
```javascript
function test (myCondition) {
  if (myCondition) {
    return "It was true";
  }
  return "It was false";
}

test(true);
test(false);
```
test(true) returns the string It was true, and test(false) returns the string It was false.

When test is called with a value of true, the if statement evaluates myCondition to see if it is true or not. Since it is true, the function returns It was true. When we call test with a value of false, myCondition is not true and the statement in the curly braces is not executed and the function returns It was false.

```javascript
function trueOrFalse(wasThatTrue) {
  if (wasThatTrue) {
    return "Yes, that was true";
  }
  return "No, that was false";
}

console.log(trueOrFalse(true));  //  Yes, that was true
console.log(trueOrFalse(false));  //  No, that was false
```


### Comparison with the Equality Operator

There are many comparison operators in JavaScript. All of these operators return a boolean true or false value.

The most basic operator is the equality operator ==. The equality operator compares two values and returns true if they're equivalent or false if they are not. Note that equality is different from assignment (=), which assigns the value on the right of the operator to a variable on the left.
```javascript
function equalityTest(myVal) {
  if (myVal == 10) {
    return "Equal";
  }
  return "Not Equal";
}
```
If myVal is equal to 10, the equality operator returns true, so the code in the curly braces will execute, and the function will return Equal. Otherwise, the function will return Not Equal. In order for JavaScript to compare two different data types (for example, numbers and strings), it must convert one type to another. This is known as Type Coercion. Once it does, however, it can compare terms as follows:
```javascript
1   ==  1  // true
1   ==  2  // false
1   == '1' // true
"3" ==  3  // true
```

```javascript
// Setup
function testEqual(val) {
  if (val == 12) {
    return "Equal";
  }
  return "Not Equal";
}

testEqual(10);

console.log(testEqual(10));  //  Not Equal
```


### Comparison with the Strict Equality Operator

Strict equality (===) is the counterpart to the equality operator (==). However, unlike the equality operator, which attempts to convert both values being compared to a common type, the strict equality operator does not perform a type conversion.

If the values being compared have different types, they are considered unequal, and the strict equality operator will return false.

Examples
```javascript
3 ===  3  // true
3 === '3' // false
```
In the second example, 3 is a Number type and '3' is a String type.

```javascript
function testStrict(val) {
  if (val === 7) {
    return "Equal";
  }
  return "Not Equal";
}

testStrict(10);

console.log(testStrict(10));  //  Not Equal
```


### Practice comparing different values

In the last two challenges, we learned about the equality operator (==) and the strict equality operator (===). Let's do a quick review and practice using these operators some more.

If the values being compared are not of the same type, the equality operator will perform a type conversion, and then evaluate the values. However, the strict equality operator will compare both the data type and value as-is, without converting one type to the other.

Examples

3 == '3' returns true because JavaScript performs type conversion from string to number. 3 === '3' returns false because the types are different and type conversion is not performed.

Note: In JavaScript, you can determine the type of a variable or a value with the typeof operator, as follows:
```javascript
typeof 3
typeof '3'
```
typeof 3 returns the string number, and typeof '3' returns the string string.

```javascript
function compareEquality(a, b) {
  if (a === b) {
    return "Equal";
  }
  return "Not Equal";
}

compareEquality(10, "10");

console.log(compareEquality(10, "10"));  //  Not Equal
```


### Comparison with the Inequality Operator

The inequality operator (!=) is the opposite of the equality operator. It means not equal and returns false where equality would return true and vice versa. Like the equality operator, the inequality operator will convert data types of values while comparing.

Examples
```javascript
1 !=  2    // true
1 != "1"   // false
1 != '1'   // false
1 != true  // false
0 != false // false
```

```javascript
function testNotEqual(val) {
  if (val != 99) {
    return "Not Equal";
  }
  return "Equal";
}

testNotEqual(10);

console.log(testNotEqual(10));  //  Not Equal
```


### Comparison with the Strict Inequality Operator

The strict inequality operator (!==) is the logical opposite of the strict equality operator. It means "Strictly Not Equal" and returns false where strict equality would return true and vice versa. The strict inequality operator will not convert data types.

Examples
```javascript
3 !==  3  // false
3 !== '3' // true
4 !==  3  // true
```

```javascript
function testStrictNotEqual(val) {
  if (val !== 17) {
    return "Not Equal";
  }
  return "Equal";
}

testStrictNotEqual(10);

console.log(testStrictNotEqual(10));  //  Not Equal
```


### Comparison with the Greater Than Operator

The greater than operator (>) compares the values of two numbers. If the number to the left is greater than the number to the right, it returns true. Otherwise, it returns false.

Like the equality operator, the greater than operator will convert data types of values while comparing.

Examples
```javascript
5   >  3  // true
7   > '3' // true
2   >  3  // false
'1' >  9  // false
```

```javascript
function testGreaterThan(val) {
  if (val > 100) {
    return "Over 100";
  }

  if (val > 10) {
    return "Over 10";
  }

  return "10 or Under";
}

testGreaterThan(10);

console.log(testGreaterThan(10));  //  10 or Under
```


### Comparison with the Greater Than Or Equal To Operator

The greater than or equal to operator (>=) compares the values of two numbers. If the number to the left is greater than or equal to the number to the right, it returns true. Otherwise, it returns false.

Like the equality operator, the greater than or equal to operator will convert data types while comparing.

Examples
```javascript
6   >=  6  // true
7   >= '3' // true
2   >=  3  // false
'7' >=  9  // false
```

```javascript
function testGreaterOrEqual(val) {
  if (val >= 20) {
    return "20 or Over";
  }

  if (val >= 10) {
    return "10 or Over";
  }

  return "Less than 10";
}

testGreaterOrEqual(10);

console.log(testGreaterOrEqual(10));  //  10 or Over
```


### Comparison with the Less Than Operator

The less than operator (<) compares the values of two numbers. If the number to the left is less than the number to the right, it returns true. Otherwise, it returns false. Like the equality operator, the less than operator converts data types while comparing.

Examples
```javascript
2   < 5  // true
'3' < 7  // true
5   < 5  // false
3   < 2  // false
'8' < 4  // false
```
```javascript
function testLessThan(val) {
  if (val < 25) {
    return "Under 25";
  }

  if (val < 55) {
    return "Under 55";
  }

  return "55 or Over";
}

testLessThan(10);

console.log(testLessThan(10));  //  Under 25
```


### Comparison with the Less Than Or Equal To Operator

The less than or equal to operator (<=) compares the values of two numbers. If the number to the left is less than or equal to the number to the right, it returns true. If the number on the left is greater than the number on the right, it returns false. Like the equality operator, the less than or equal to operator converts data types.

Examples
```javascript
4   <= 5  // true
'7' <= 7  // true
5   <= 5  // true
3   <= 2  // false
'8' <= 4  // false
```

```javascript
function testLessOrEqual(val) {
  if (val <= 12) {
    return "Smaller Than or Equal to 12";
  }

  if (val <= 24) {
    return "Smaller Than or Equal to 24";
  }

  return "More Than 24";
}

testLessOrEqual(10);

console.log(testLessOrEqual(10));  //  Smaller Than or Equal to 12
```


### Comparisons with the Logical And Operator

Sometimes you will need to test more than one thing at a time. The logical and operator (&&) returns true if and only if the operands to the left and right of it are true.

The same effect could be achieved by nesting an if statement inside another if.
```javascript
if (num > 5) {
  if (num < 10) {
    return "Yes";
  }
}
return "No";
```
This code will return Yes if num is greater than 5 and less than 10. The same logic can be written with the logical and operator.
```javascript
if (num > 5 && num < 10) {
  return "Yes";
}
return "No";
```

```javascript
function testLogicalAnd(val) {
  if (val <= 50 && val >= 25) {
    return "Yes";
  }
  return "No";
}

testLogicalAnd(10);

console.log(testLogicalAnd(10));  //  No
```


### Comparisons with the Logical Or Operator

The logical or operator (||) returns true if either of the operands is true. Otherwise, it returns false.

The logical or operator is composed of two pipe symbols: (||). This can typically be found between your Backspace and Enter keys.

The pattern below should look familiar from prior waypoints.
```javascript
if (num > 10) {
  return "No";
}
if (num < 5) {
  return "No";
}
return "Yes";
```
This code will return Yes if num is between 5 and 10 (5 and 10 included). The same logic can be written with the logical or operator.
```javascript
if (num > 10 || num < 5) {
  return "No";
}
return "Yes";
```

```javascript
function testLogicalOr(val) {
  if (val < 10 || val > 20) {
    return "Outside";
  }
  return "Inside";
}

testLogicalOr(15);

console.log(testLogicalOr(15));  //  Inside
```


### Introducing Else Statements

When a condition for an if statement is true, the block of code following it is executed. What about when that condition is false? Normally nothing would happen. With an else statement, an alternate block of code can be executed.
```javascript
if (num > 10) {
  return "Bigger than 10";
} else {
  return "10 or Less";
}
```

```javascript
function testElse(val) {
  let result = "";
  if (val > 5) {
    result = "Bigger than 5";
  } else {
    result = "5 or Smaller";
  }
  return result;
}

testElse(4);

console.log(testElse(4));  //  5 or smaller
```


### Introducing Else If Statements

If you have multiple conditions that need to be addressed, you can chain if statements together with else if statements.
```javascript
if (num > 15) {
  return "Bigger than 15";
} else if (num < 5) {
  return "Smaller than 5";
} else {
  return "Between 5 and 15";
}
```

```javascript
function testElseIf(val) {
  if (val > 10) {
    return "Greater than 10";
  } else if (val < 5) {
      return "Smaller than 5";
  } else {
    return "Between 5 and 10";
  }
}

testElseIf(7);

console.log(testElseIf(7));  //  Between 5 and 10
```


### Logical Order in If Else Statements

Order is important in if, else if statements.

The function is executed from top to bottom so you will want to be careful of what statement comes first.

Take these two functions as an example.

Here's the first:
```javascript
function foo(x) {
  if (x < 1) {
    return "Less than one";
  } else if (x < 2) {
    return "Less than two";
  } else {
    return "Greater than or equal to two";
  }
}
```
And the second just switches the order of the statements:
```javascript
function bar(x) {
  if (x < 2) {
    return "Less than two";
  } else if (x < 1) {
    return "Less than one";
  } else {
    return "Greater than or equal to two";
  }
}
```
While these two functions look nearly identical if we pass a number to both we get different outputs.
```javascript
foo(0)
bar(0)
```
foo(0) will return the string Less than one, and bar(0) will return the string Less than two.

```javascript
function orderMyLogic(val) {
  if (val < 5) {
    return "Less than 5";
  } else if (val < 10) {
    return "Less than 10";
  } else {
    return "Greater than or equal to 10";
  }
}

orderMyLogic(7);

console.log(orderMyLogic(7));  //  Less than 10
```


### Chaining If Else Statements

if/else statements can be chained together for complex logic. Here is pseudocode of multiple chained if / else if statements:
```javascript
if (condition1) {
  statement1
} else if (condition2) {
  statement2
} else if (condition3) {
  statement3
. . .
} else {
  statementN
}
```

```javascript
function testSize(num) {
  if (num < 5) {
    return "Tiny";
  } else if (num < 10) {
    return "Small";
  } else if (num < 15) {
    return "Medium";
  } else if (num < 20) {
    return "Large";
  } else {
    return "Huge";
  }
}

testSize(7);

console.log(testSize(7));  //  Small
```


### Golf Code

In the game of Golf, each hole has a par, meaning, the average number of strokes a golfer is expected to make in order to sink the ball in the hole to complete the play. Depending on how far above or below par your strokes are, there is a different nickname.

Your function will be passed par and strokes arguments. Return the correct string according to this table which lists the strokes in order of priority; top (highest) to bottom (lowest):
```javascript
//  Strokes	      Return

//  1             "Hole-in-one!"
//  <= par - 2    "Eagle"
//  par - 1       "Birdie"
//  par           "Par"
//  par + 1       "Bogey"
//  par + 2       "Double Bogey"
//  >= par + 3    "Go Home!"
```

par and strokes will always be numeric and positive. We have added an array of all the names for your convenience.

```javascript
const names = ["Hole-in-one!", "Eagle", "Birdie", "Par", "Bogey", "Double Bogey", "Go Home!"];

function golfScore(par, strokes) {
  if (strokes == 1) {
    return names[0]; 
  } else if (strokes <= par - 2) {
    return names[1];
  } else if (strokes == par - 1) {
    return names[2];
  } else if (strokes == par) {
    return names[3];
  } else if (strokes == par + 1) {
    return names[4];
  } else if (strokes == par + 2) {
    return names[5];
  } else {
    return names[6];
  }
}

golfScore(5, 4);

console.log(golfScore(5, 4));  //  Birdie
```


### Selecting from Many Options with Switch Statements

If you need to match one value against many options, you can use a switch statement. A switch statement compares the value to the case statements which define various possible values. Any valid JavaScript statements can be executed inside a case block and will run from the first matched case value until a break is encountered.

Here is an example of a switch statement:
```javascript
switch (fruit) {
  case "apple":
    console.log("The fruit is an apple");
    break;
  case "orange":
    console.log("The fruit is an orange");
    break;
}
```
case values are tested with strict equality (===). The break tells JavaScript to stop executing statements. If the break is omitted, the next statement will be executed.

```javascript
function caseInSwitch(val) {
  let answer = "";
  switch (val) {
    case 1:
      answer = "alpha";
      break;
    case 2:
      answer = "beta";
      break;
    case 3:
      answer = "gamma";
      break;
    case 4:
      answer = "delta";
      break;
  }
  return answer;
}

caseInSwitch(1);

console.log(caseInSwitch(1));  //  alpha
console.log(caseInSwitch(2));  //  beta
console.log(caseInSwitch(3));  //  gamma
console.log(caseInSwitch(4));  //  delta
```


### Adding a Default Option in Switch Statements

In a switch statement you may not be able to specify all possible values as case statements. Instead, you can add the default statement which will be executed if no matching case statements are found. Think of it like the final else statement in an if/else chain.

A default statement should be the last case.
```javascript
switch (num) {
  case value1:
    statement1;
    break;
  case value2:
    statement2;
    break;
...
  default:
    defaultStatement;
    break;
}
```

```javascript
function switchOfStuff(val) {
  let answer = "";
  switch (val) {
    case "a":
      answer = "apple";
      break;
    case "b":
      answer = "bird";
      break;
    case "c":
      answer = "cat";
      break;
    default:
      answer = "stuff";
      break;
  }
  return answer;
}

switchOfStuff(1);

console.log(switchOfStuff("a"));  //  apple
console.log(switchOfStuff("b"));  //  bird
console.log(switchOfStuff("c"));  //  cat
console.log(switchOfStuff("d"));  //  stuff
console.log(switchOfStuff("4"));  //  stuff
console.log(switchOfStuff(1));    //  stuff
```


### Multiple Identical Options in Switch Statements

If the break statement is omitted from a switch statement's case, the following case statement(s) are executed until a break is encountered. If you have multiple inputs with the same output, you can represent them in a switch statement like this:
```javascript
let result = "";
switch (val) {
  case 1:
  case 2:
  case 3:
    result = "1, 2, or 3";
    break;
  case 4:
    result = "4 alone";
}
```
Cases for 1, 2, and 3 will all produce the same result.

```javascript
function sequentialSizes(val) {
  let answer = "";
  switch (val) {
    case 1:
    case 2:
    case 3:
      answer = "Low";
      break;
    case 4:
    case 5:
    case 6:
      answer = "Mid";
      break;
    case 7:
    case 8:
    case 9:
      answer = "High";
  }
  return answer;
}

sequentialSizes(1);

console.log(sequentialSizes(1));  //  Low
console.log(sequentialSizes(2));  //  Low
console.log(sequentialSizes(3));  //  Low
console.log(sequentialSizes(4));  //  Mid
console.log(sequentialSizes(5));  //  Mid
console.log(sequentialSizes(6));  //  Mid
console.log(sequentialSizes(7));  //  High
console.log(sequentialSizes(8));  //  High
console.log(sequentialSizes(9));  //  High
```


### Replacing If Else Chains with Switch

If you have many options to choose from, a switch statement can be easier to write than many chained if/else if statements. The following:
```javascript
if (val === 1) {
  answer = "a";
} else if (val === 2) {
  answer = "b";
} else {
  answer = "c";
}
```
can be replaced with:
```javascript
switch (val) {
  case 1:
    answer = "a";
    break;
  case 2:
    answer = "b";
    break;
  default:
    answer = "c";
}
```

```javascript
function chainToSwitch(val) {
  let answer = "";
  switch (val) {
    case "bob":
      answer = "Marley";
      break;
    case 42:
      answer = "The Answer";
    break;
      case 1:
      answer = "There is no #1";
    break;
      case 99:
      answer = "Missed me by this much!";
    break;
      case 7:
      answer = "Ate Nine";
    break;
  }
  return answer;
}

chainToSwitch(7);

console.log(chainToSwitch("bob"));  //  Marley
console.log(chainToSwitch(42));  //  The Answer
console.log(chainToSwitch(1));  //  There is no #1
console.log(chainToSwitch(99));  //  Missed me by this much!
console.log(chainToSwitch(7));  //  Ate Nine
console.log(chainToSwitch("John"));  //
console.log(chainToSwitch(156));  //
```


### Returning Boolean Values from Functions

You may recall from Comparison with the Equality Operator that all comparison operators return a boolean true or false value.

Sometimes people use an if/else statement to do a comparison, like this:
```javascript
function isEqual(a, b) {
  if (a === b) {
    return true;
  } else {
    return false;
  }
}
```
But there's a better way to do this. Since === returns true or false, we can return the result of the comparison:
```javascript
function isEqual(a, b) {
  return a === b;
}
```

```javascript
function isLess(a, b) {
  return a < b;
}

isLess(10, 15);
isLess(15, 10);

console.log(isLess(10, 15));  //  true
console.log(isLess(15, 10));  //  false
```


### Return Early Pattern for Functions

When a return statement is reached, the execution of the current function stops and control returns to the calling location.

Example
```javascript
function myFun() {
  console.log("Hello");
  return "World";
  console.log("byebye")
}
myFun();
```
The above will display the string Hello in the console, and return the string World. The string byebye will never display in the console, because the function exits at the return statement.

```javascript
function abTest(a, b) {
  if (a < 0) {
    return;
  } else if (b < 0) {
    return;
  }

  return Math.round(Math.pow(Math.sqrt(a) + Math.sqrt(b), 2));
}

abTest(2,2);

console.log(abTest(2,2));  //  8
console.log(abTest(-2,2));  //  undefined
console.log(abTest(2,-2));  //  undefined
```


### Counting Cards

In the casino game Blackjack, a player can determine whether they have an advantage on the next hand over the house by keeping track of the relative number of high and low cards remaining in the deck. This is called Card Counting.

Having more high cards remaining in the deck favors the player. Each card is assigned a value according to the table below. When the count is positive, the player should bet high. When the count is zero or negative, the player should bet low.
```javascript
//  Count         Change Cards
//   +1           2, 3, 4, 5, 6
//    0              7, 8, 9
//   -1      10, 'J', 'Q', 'K', 'A'
```
You will write a card counting function. It will receive a card parameter, which can be a number or a string, and increment or decrement the global count variable according to the card's value (see table). The function will then return a string with the current count and the string Bet if the count is positive, or Hold if the count is zero or negative. The current count and the player's decision (Bet or Hold) should be separated by a single space.

Example Outputs: -3 Hold or 5 Bet

Hint
Do NOT reset count to 0 when value is 7, 8, or 9.
Do NOT return an array.
Do NOT include quotes (single or double) in the output.

```javascript
let count = 0;

function cc(card) {

 if (card == 2 || card == 3 || card == 4 || card == 5 || card == 6) {
     count++;
 } else if (card == 7 || card == 8 || card == 9) {
     count += 0;
 } else if (card == 10 || card == "J" || card == "Q" || card == "K" || card == "A") {
     count--;
 }

 if (count > 0){
 return count + " Bet";
 } else {
   return count + " Hold";
 }
}

cc(2); cc(3); cc(7); cc('K'); cc('A');

count = 0;
console.log(cc(2));  //  1 Bet
console.log(cc(3));  //  2 Bet
console.log(cc(7));  //  2 Bet
console.log(cc('K'));  //  1 Bet
console.log(cc('A'));  //  0 Hold
```


### Build JavaScript Objects

You may have heard the term object before.

Objects are similar to arrays, except that instead of using indexes to access and modify their data, you access the data in objects through what are called properties.

Objects are useful for storing data in a structured way, and can represent real world objects, like a cat.

Here's a sample cat object:
```javascript
const cat = {
  "name": "Whiskers",
  "legs": 4,
  "tails": 1,
  "enemies": ["Water", "Dogs"]
};
```
In this example, all the properties are stored as strings, such as name, legs, and tails. However, you can also use numbers as properties. You can even omit the quotes for single-word string properties, as follows:
```javascript
const anotherObject = {
  make: "Ford",
  5: "five",
  "model": "focus"
};
```
However, if your object has any non-string properties, JavaScript will automatically typecast them as strings.

```javascript
const myDog = {
  "name": "Kurama",
  legs: 4,
  tails: 9,
  friends: ["Naruto"]
};

console.log(myDog);  //  {name: 'Kurama', legs: 4, tails: 9, friends: [ 'Naruto' ]}
```


### Accessing Object Properties with Dot Notation

There are two ways to access the properties of an object: dot notation (.) and bracket notation ([]), similar to an array.

Dot notation is what you use when you know the name of the property you're trying to access ahead of time.

Here is a sample of using dot notation (.) to read an object's property:
```javascript
const myObj = {
  prop1: "val1",
  prop2: "val2"
};

const prop1val = myObj.prop1;
const prop2val = myObj.prop2;
```
prop1val would have a value of the string val1, and prop2val would have a value of the string val2.

```javascript
const testObj = {
  "hat": "ballcap",
  "shirt": "jersey",
  "shoes": "cleats"
};

const hatValue = testObj.hat;
const shirtValue = testObj.shirt;

console.log(hatValue);  //  ballcap
console.log(shirtValue);  //  jersey
```


### Accessing Object Properties with Bracket Notation

The second way to access the properties of an object is bracket notation ([]). If the property of the object you are trying to access has a space in its name, you will need to use bracket notation.

However, you can still use bracket notation on object properties without spaces.

Here is a sample of using bracket notation to read an object's property:
```javascript
const myObj = {
  "Space Name": "Kirk",
  "More Space": "Spock",
  "NoSpace": "USS Enterprise"
};

myObj["Space Name"];
myObj['More Space'];
myObj["NoSpace"];
```
myObj["Space Name"] would be the string Kirk, myObj['More Space'] would be the string Spock, and myObj["NoSpace"] would be the string USS Enterprise.

Note that property names with spaces in them must be in quotes (single or double).

```javascript
const testObj2 = {
  "an entree": "hamburger",
  "my side": "veggies",
  "the drink": "water"
};

const entreeValue = testObj["an entree"];
const drinkValue = testObj["the drink"];

console.log(testObj["an entree"]);  //  hamburger
console.log(testObj["the drink"]);  //  water
```


### Accessing Object Properties with Variables

Another use of bracket notation on objects is to access a property which is stored as the value of a variable. This can be very useful for iterating through an object's properties or when accessing a lookup table.

Here is an example of using a variable to access a property:
```javascript
const dogs = {
  Fido: "Mutt",
  Hunter: "Doberman",
  Snoopie: "Beagle"
};

const myDog = "Hunter";
const myBreed = dogs[myDog];
console.log(myBreed);
```
The string Doberman would be displayed in the console.

Note that we do not use quotes around the variable name when using it to access the property because we are using the value of the variable, not the name.

```javascript
const testObj = {
  12: "Namath",
  16: "Montana",
  19: "Unitas"
};

const playerNumber = 16;
const player = testObj[playerNumber];

console.log(player);  //  Montana
```


### Updating Object Properties

After you've created a JavaScript object, you can update its properties at any time just like you would update any other variable. You can use either dot or bracket notation to update.

For example, let's look at ourDog:
```javascript
const ourDog = {
  "name": "Camper",
  "legs": 4,
  "tails": 1,
  "friends": ["everything!"]
};
```
Since he's a particularly happy dog, let's change his name to the string Happy Camper. Here's how we update his object's name property: ourDog.name = "Happy Camper"; or ourDog["name"] = "Happy Camper"; Now when we evaluate ourDog.name, instead of getting Camper, we'll get his new name, Happy Camper.

```javascript
const myDog = {
  "name": "Coder",
  "legs": 4,
  "tails": 1,
  "friends": ["freeCodeCamp Campers"]
};

myDog.name = "Happy Coder";
myDog["name"] = "Happy Coder";

console.log(myDog.name);  //  Happy Coder
```


### Add New Properties to a JavaScript Object

You can add new properties to existing JavaScript objects the same way you would modify them.

Here's how we would add a bark property to ourDog:
```javascript
ourDog.bark = "bow-wow";
```
or
```javascript
ourDog["bark"] = "bow-wow";
```
Now when we evaluate ourDog.bark, we'll get his bark, bow-wow.

Example:
```javascript
const ourDog = {
  "name": "Camper",
  "legs": 4,
  "tails": 1,
  "friends": ["everything!"]
};

ourDog.bark = "bow-wow";
```

```javascript
const myDog = {
  "name": "Happy Coder",
  "legs": 4,
  "tails": 1,
  "friends": ["freeCodeCamp Campers"]
};

myDog.bark = "woof";
myDog.["bark"] = "woof";

console.log(myDog.bark);  //  woof
```


### Delete Properties from a JavaScript Object

We can also delete properties from objects like this:
```javascript
delete ourDog.bark;
```
Example:
```javascript
const ourDog = {
  "name": "Camper",
  "legs": 4,
  "tails": 1,
  "friends": ["everything!"],
  "bark": "bow-wow"
};

delete ourDog.bark;
```
After the last line shown above, ourDog looks like:
```javascript
{
  "name": "Camper",
  "legs": 4,
  "tails": 1,
  "friends": ["everything!"]
}
```

```javascript
const myDog = {
  "name": "Happy Coder",
  "legs": 4,
  "tails": 1,
  "friends": ["freeCodeCamp Campers"],
  "bark": "woof"
};

delete myDog.tails;

console.log(myDog);
/*
{
  name: 'Happy Coder',
  legs: 4,
  friends: [ 'freeCodeCamp Campers' ],
  bark: 'woof'
}
*/
```


### Using Objects for Lookups

Objects can be thought of as a key/value storage, like a dictionary. If you have tabular data, you can use an object to lookup values rather than a switch statement or an if/else chain. This is most useful when you know that your input data is limited to a certain range.

Here is an example of an article object:
```javascript
const article = {
  "title": "How to create objects in JavaScript",
  "link": "https://www.freecodecamp.org/news/a-complete-guide-to-creating-objects-in-javascript-b0e2450655e8/",
  "author": "Kaashan Hussain",
  "language": "JavaScript",
  "tags": "TECHNOLOGY",
  "createdAt": "NOVEMBER 28, 2018"
};

const articleAuthor = article["author"];
const articleLink = article["link"];

const value = "title";
const valueLookup = article[value];
```
articleAuthor is the string Kaashan Hussain, articleLink is the string https://www.freecodecamp.org/news/a-complete-guide-to-creating-objects-in-javascript-b0e2450655e8/, and valueLookup is the string How to create objects in JavaScript.

```javascript
function phoneticLookup(val) {
  let result = "";

  const lookup = {
    "alpha": "Adams",
    "bravo": "Boston",
    "charlie": "Chicago",
    "delta": "Denver",
    "echo": "Easy",
    "foxtrot": "Frank"
  }
  result = lookup[val];
  return result;
}

phoneticLookup("alpha");

console.log(phoneticLookup("alpha"));  //  Adams
console.log(phoneticLookup("bravo"));  //  Boston
console.log(phoneticLookup("charlie"));  //  Chicago
console.log(phoneticLookup("delta"));  //  Denver
console.log(phoneticLookup("echo"));  //  Easy
console.log(phoneticLookup("foxtrot"));  //  Frank
console.log(phoneticLookup(""));  //  undefined
```


### Testing Objects for Properties

To check if a property on a given object exists or not, you can use the .hasOwnProperty() method. someObject.hasOwnProperty(someProperty) returns true or false depending on if the property is found on the object or not.

Example
```javascript
function checkForProperty(object, property) {
  return object.hasOwnProperty(property);
}

checkForProperty({ top: 'hat', bottom: 'pants' }, 'top'); true
checkForProperty({ top: 'hat', bottom: 'pants' }, 'middle'); false
```
The first checkForProperty function call returns true, while the second returns false.

```javascript
function checkObj(obj, checkProp) {
  let ToF = obj.hasOwnProperty(checkProp);
    switch (ToF) {
      case true:
        return obj[checkProp];
      case false:
        return "Not Found";
    }
}

console.log(checkObj({gift: "pony", pet: "kitten", bed: "sleigh"}, "gift"));  //  pony
console.log(checkObj({gift: "pony", pet: "kitten", bed: "sleigh"}, "pet"));  //  kitten
console.log(checkObj({gift: "pony", pet: "kitten", bed: "sleigh"}, "house"));  //  Not Found
console.log(checkObj({city: "Seattle"}, "city"));  //  Seattle
console.log(checkObj({city: "Seattle"}, "district"));  //  Not Found
console.log(checkObj({pet: "kitten", bed: "sleigh"}, "gift"));  //  Not Found
```


### Manipulating Complex Objects

Sometimes you may want to store data in a flexible Data Structure. A JavaScript object is one way to handle flexible data. They allow for arbitrary combinations of strings, numbers, booleans, arrays, functions, and objects.

Here's an example of a complex data structure:
```javascript
const ourMusic = [
  {
    "artist": "Daft Punk",
    "title": "Homework",
    "release_year": 1997,
    "formats": [ 
      "CD", 
      "Cassette", 
      "LP"
    ],
    "gold": true
  }
];
```
This is an array which contains one object inside. The object has various pieces of metadata about an album. It also has a nested formats array. If you want to add more album records, you can do this by adding records to the top level array. Objects hold data in a property, which has a key-value format. In the example above, "artist": "Daft Punk" is a property that has a key of artist and a value of Daft Punk.

Note: You will need to place a comma after every object in the array, unless it is the last object in the array.

```javascript
const myMusic = [
  {
    "artist": "Barış Manço",
    "title": "Darısı Başınıza",
    "release_year": 1969,
    "formats": [
      "Cassette",
      "LP"
    ],
    "gold": true
  },
  {
    "artist": "Billy Joel",
    "title": "Piano Man",
    "release_year": 1973,
    "formats": [
      "CD",
      "8T",
      "LP"
    ],
    "gold": true
  }
];

console.log(myMusic);
/*
[
  {
    artist: 'Barış Manço',
    title: 'Darısı Başınıza',
    release_year: 1969,
    formats: [ 'Cassette', 'LP' ],
    gold: true
  },
  {
    artist: 'Billy Joel',
    title: 'Piano Man',
    release_year: 1973,
    formats: [ 'CD', '8T', 'LP' ],
    gold: true
  }
]
*/
```


### Accessing Nested Objects

The sub-properties of objects can be accessed by chaining together the dot or bracket notation.

Here is a nested object:
```javascript
const ourStorage = {
  "desk": {
    "drawer": "stapler"
  },
  "cabinet": {
    "top drawer": { 
      "folder1": "a file",
      "folder2": "secrets"
    },
    "bottom drawer": "soda"
  }
};

ourStorage.cabinet["top drawer"].folder2;
ourStorage.desk.drawer;
```
ourStorage.cabinet["top drawer"].folder2 would be the string secrets, and ourStorage.desk.drawer would be the string stapler.

```javascript
const myStorage = {
  "car": {
    "inside": {
      "glove box": "maps",
      "passenger seat": "crumbs"
    },
    "outside": {
    "trunk": "jack"
    }
  }
};

const gloveBoxContents = myStorage.car.inside["glove box"];

console.log(gloveBoxContents);  //  maps
```


### Accessing Nested Arrays

As we have seen in earlier examples, objects can contain both nested objects and nested arrays. Similar to accessing nested objects, array bracket notation can be chained to access nested arrays.

Here is an example of how to access a nested array:
```javascript
const ourPets = [
  {
    animalType: "cat",
    names: [
      "Meowzer",
      "Fluffy",
      "Kit-Cat"
    ]
  },
  {
    animalType: "dog",
    names: [
      "Spot",
      "Bowser",
      "Frankie"
    ]
  }
];

ourPets[0].names[1];
ourPets[1].names[0];
```
ourPets[0].names[1] would be the string Fluffy, and ourPets[1].names[0] would be the string Spot.

```javascript
const myPlants = [
  {
    type: "flowers",
    list: [
      "rose",
      "tulip",
      "dandelion"
    ]
  },
  {
    type: "trees",
    list: [
      "fir",
      "pine",
      "birch"
    ]
  }
];

const secondTree = myPlants[1].list[1];

console.log(secondTree);  //  pine
```


### Record Collection

You are creating a function that aids in the maintenance of a musical album collection. The collection is organized as an object that contains multiple albums which are also objects. Each album is represented in the collection with a unique **id** as the property name. Within each album object, there are various properties describing information about the album. Not all albums have complete information.

The **updateRecords** function takes 4 arguments represented by the following function parameters:

  * **records** - an object containing several individual albums
  * **id** - a number representing a specific album in the **records** object
  * **prop** - a string representing the name of the album’s property to update
  * **value** - a string containing the information used to update the album’s property

Complete the function using the rules below to modify the object passed to the function.

  * Your function must always return the entire **records** object.
  * If **value** is an empty string, delete the given prop property from the album.
  * If **prop** isn't **tracks** and **value** isn't an empty string, assign the **value** to that album's **prop**.
  * If **prop** is **tracks** and **value** isn't an empty string, but the album doesn't have a **tracks** property, create an empty array and add **value** to it.
  * If prop is **tracks** and **value** isn't an empty string, add **value** to the end of the album's existing tracks array.

Note: A copy of the **recordCollection** object is used for the tests. You should not directly modify the **recordCollection** object.

```javascript
const recordCollection = {
  2548: {
    albumTitle: 'Slippery When Wet',
    artist: 'Bon Jovi',
    tracks: ['Let It Rock', 'You Give Love a Bad Name']
  },
  2468: {
    albumTitle: '1999',
    artist: 'Prince',
    tracks: ['1999', 'Little Red Corvette']
  },
  1245: {
    artist: 'Robert Palmer',
    tracks: []
  },
  5439: {
    albumTitle: 'ABBA Gold'
  }
};

function updateRecords(records, id, prop, value) {
  if (prop !== 'tracks' && value !== "") {
    records[id][prop] = value
  } else if (prop === 'tracks' && records[id].hasOwnProperty('tracks') === false) {
    records[id][prop] = [value]
  } else if (prop === 'tracks' && value !== "") {
    records[id][prop].push(value)
  } else if (value === "") {
    delete records[id][prop]
  }
  return records;
}

updateRecords(recordCollection, 5439, 'artist', 'ABBA');

console.log(recordCollection);
console.log(updateRecords(recordCollection, 5439, "tracks", "Take a Chance on Me"));
console.log(updateRecords(recordCollection, 2548, "artist", ""));
console.log(updateRecords(recordCollection, 1245, "tracks", "Addicted to Love"));
console.log(updateRecords(recordCollection, 2468, "tracks", "Free"));
console.log(updateRecords(recordCollection, 2548, "tracks", ""));
console.log(updateRecords(recordCollection, 1245, "albumTitle", "Riptide"));
```


### Iterate with JavaScript While Loops

You can run the same code multiple times by using a loop.

The first type of loop we will learn is called a while loop because it runs while a specified condition is true and stops once that condition is no longer true.
```javascript
const ourArray = [];
let i = 0;

while (i < 5) {
  ourArray.push(i);
  i++;
}
```
In the code example above, the while loop will execute 5 times and append the numbers 0 through 4 to ourArray.

Let's try getting a while loop to work by pushing values to an array.

```javascript
const myArray = [];
let i = 5;

while (i >= 0) {
  myArray.push(i);
  i--;
}

console.log(myArray);  //  [5, 4, 3, 2, 1, 0]
```


### Iterate with JavaScript For Loops

You can run the same code multiple times by using a loop.

The most common type of JavaScript loop is called a for loop because it runs for a specific number of times.

For loops are declared with three optional expressions separated by semicolons:

for (a; b; c), where a is the initialization statement, b is the condition statement, and c is the final expression.

The initialization statement is executed one time only before the loop starts. It is typically used to define and setup your loop variable.

The condition statement is evaluated at the beginning of every loop iteration and will continue as long as it evaluates to true. When the condition is false at the start of the iteration, the loop will stop executing. This means if the condition starts as false, your loop will never execute.

The final expression is executed at the end of each loop iteration, prior to the next condition check and is usually used to increment or decrement your loop counter.

In the following example we initialize with i = 0 and iterate while our condition i < 5 is true. We'll increment i by 1 in each loop iteration with i++ as our final expression.
```javascript
const ourArray = [];

for (let i = 0; i < 5; i++) {
  ourArray.push(i);
}
```
ourArray will now have the value [0, 1, 2, 3, 4].

```javascript
const myArray = [];

for (let i = 1; i <= 5; i++) {
  myArray.push(i);
}

console.log(myArray);  //  [1, 2, 3, 4, 5]
```


### Iterate Odd Numbers With a For Loop

For loops don't have to iterate one at a time. By changing our final-expression, we can count by even numbers.

We'll start at i = 0 and loop while i < 10. We'll increment i by 2 each loop with i += 2.
```javascript
const ourArray = [];

for (let i = 0; i < 10; i += 2) {
  ourArray.push(i);
}
```
ourArray will now contain [0, 2, 4, 6, 8]. Let's change our initialization so we can count by odd numbers.

```javascript
const myArray = [];

for (let i = 1; i < 10; i += 2) {
  myArray.push(i);
}

console.log(myArray);  //  [1, 3, 5, 7, 9]
```


### Count Backwards With a For Loop

A for loop can also count backwards, so long as we can define the right conditions.

In order to decrement by two each iteration, we'll need to change our initialization, condition, and final expression.

We'll start at i = 10 and loop while i > 0. We'll decrement i by 2 each loop with i -= 2.
```javascript
const ourArray = [];

for (let i = 10; i > 0; i -= 2) {
  ourArray.push(i);
}
```
ourArray will now contain [10, 8, 6, 4, 2]. Let's change our initialization and final expression so we can count backwards by twos to create an array of descending odd numbers.

```javascript
const myArray = [];

for(let i = 9; i > 0; i -= 2) {
  myArray.push(i);
}

console.log(myArray);  //  [9, 7, 5, 3, 1]
```


### Iterate Through an Array with a For Loop

A common task in JavaScript is to iterate through the contents of an array. One way to do that is with a for loop. This code will output each element of the array arr to the console:
```javascript
const arr = [10, 9, 8, 7, 6];

for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);
}
```
Remember that arrays have zero-based indexing, which means the last index of the array is length - 1. Our condition for this loop is i < arr.length, which stops the loop when i is equal to length. In this case the last iteration is i === 4 i.e. when i becomes equal to arr.length - 1 and outputs 6 to the console. Then i increases to 5, and the loop terminates because i < arr.length is false.

```javascript
const myArr = [2, 3, 4, 5, 6];

let total = 0;

for (let i = 0; i < myArr.length; i++) {
  total = total + myArr[i];
}

console.log(total);  //  20
```


### Nesting For Loops

If you have a multi-dimensional array, you can use the same logic as the prior waypoint to loop through both the array and any sub-arrays. Here is an example:
```javascript
const arr = [
  [1, 2], [3, 4], [5, 6]
];

for (let i = 0; i < arr.length; i++) {
  for (let j = 0; j < arr[i].length; j++) {
    console.log(arr[i][j]);
  }
}
```
This outputs each sub-element in arr one at a time. Note that for the inner loop, we are checking the .length of arr[i], since arr[i] is itself an array.

```javascript
function multiplyAll(arr) {
  let product = 1;
    for (let i = 0; i < arr.length; i++) {
      for (let j = 0; j < arr[i].length; j++) {
        product = product * arr[i][j];
      }
    }
  return product;
}

multiplyAll([[1, 2], [3, 4], [5, 6, 7]]);

console.log(multiplyAll([[1], [2], [3]]));  //  6
console.log(multiplyAll([[1, 2], [3, 4], [5, 6, 7]]));  //  5040
console.log(multiplyAll([[5, 1], [0.2, 4, 0.5], [3, 9]]));  //  54
```


### Iterate with JavaScript Do...While Loops

The next type of loop you will learn is called a do...while loop. It is called a do...while loop because it will first do one pass of the code inside the loop no matter what, and then continue to run the loop while the specified condition evaluates to true.
```javascript
const ourArray = [];
let i = 0;

do {
  ourArray.push(i);
  i++;
} while (i < 5);
```
The example above behaves similar to other types of loops, and the resulting array will look like [0, 1, 2, 3, 4]. However, what makes the do...while different from other loops is how it behaves when the condition fails on the first check. Let's see this in action. Here is a regular while loop that will run the code in the loop as long as i < 5:
```javascript
const ourArray = []; 
let i = 5;

while (i < 5) {
  ourArray.push(i);
  i++;
}
```
In this example, we initialize the value of ourArray to an empty array and the value of i to 5. When we execute the while loop, the condition evaluates to false because i is not less than 5, so we do not execute the code inside the loop. The result is that ourArray will end up with no values added to it, and it will still look like [] when all of the code in the example above has completed running. Now, take a look at a do...while loop:
```javascript
const ourArray = []; 
let i = 5;

do {
  ourArray.push(i);
  i++;
} while (i < 5);
```
In this case, we initialize the value of i to 5, just like we did with the while loop. When we get to the next line, there is no condition to evaluate, so we go to the code inside the curly braces and execute it. We will add a single element to the array and then increment i before we get to the condition check. When we finally evaluate the condition i < 5 on the last line, we see that i is now 6, which fails the conditional check, so we exit the loop and are done. At the end of the above example, the value of ourArray is [5]. Essentially, a do...while loop ensures that the code inside the loop will run at least once. Let's try getting a do...while loop to work by pushing values to an array.

```javascript
const myArray = [];
let i = 10;

do {
  myArray.push(i);
  i++;
} while (i < 5);

console.log(myArray);  //  [10]
```


### Replace Loops using Recursion

Recursion is the concept that a function can be expressed in terms of itself. To help understand this, start by thinking about the following task: multiply the first n elements of an array to create the product of those elements. Using a for loop, you could do this:
```javascript
  function multiply(arr, n) {
    let product = 1;
    for (let i = 0; i < n; i++) {
      product *= arr[i];
    }
    return product;
  }
```
However, notice that multiply(arr, n) == multiply(arr, n - 1) * arr[n - 1]. That means you can rewrite multiply in terms of itself and never need to use a loop.
```javascript
  function multiply(arr, n) {
    if (n <= 0) {
      return 1;
    } else {
      return multiply(arr, n - 1) * arr[n - 1];
    }
  }
```
The recursive version of multiply breaks down like this. In the base case, where n <= 0, it returns 1. For larger values of n, it calls itself, but with n - 1. That function call is evaluated in the same way, calling multiply again until n <= 0. At this point, all the functions can return and the original multiply returns the answer.

Note: Recursive functions must have a base case when they return without calling the function again (in this example, when n <= 0), otherwise they can never finish executing.

```javascript
function sum3(arr, n) {
  if (n <= 0) {
    return 0;
  } else {
    return sum3(arr, n - 1) + arr[n - 1];
  }
}

console.log(sum3([1], 0));  //  0
console.log(sum3([2, 3, 4], 1));  //  2
console.log(sum3([2, 3, 4, 5], 3));  //  9
```


### Profile Lookup

We have an array of objects representing different people in our contacts lists.

A lookUpProfile function that takes name and a property (prop) as arguments has been pre-written for you.

The function should check if name is an actual contact's firstName and the given property (prop) is a property of that contact.

If both are true, then return the "value" of that property.

If name does not correspond to any contacts then return the string No such contact.

If prop does not correspond to any valid properties of a contact found to match name then return the string No such property.

```javascript
const contacts = [
  {
    firstName: "Akira",
    lastName: "Laine",
    number: "0543236543",
    likes: ["Pizza", "Coding", "Brownie Points"],
  },
  {
    firstName: "Harry",
    lastName: "Potter",
    number: "0994372684",
    likes: ["Hogwarts", "Magic", "Hagrid"],
  },
  {
    firstName: "Sherlock",
    lastName: "Holmes",
    number: "0487345643",
    likes: ["Intriguing Cases", "Violin"],
  },
  {
    firstName: "Kristian",
    lastName: "Vos",
    number: "unknown",
    likes: ["JavaScript", "Gaming", "Foxes"],
  }
];

function lookUpProfile(name, prop) {
  for (let i = 0; i < contacts.length; i++) {
    if (contacts[i].firstName === name && contacts[i].hasOwnProperty(prop)) {
      return contacts[i][prop];
    }
  }
  for (let i = 0; i < contacts.length; i++)  {
    if (contacts[i].firstName === name && !contacts[i].hasOwnProperty(prop)) {
      return "No such property";
    }
  }
  for (let i = 0; i < contacts.length; i++)  {
    if (contacts[i].firstName !== name && contacts[i].hasOwnProperty(prop)) {
      return "No such contact";
    }
  }
  for (let i = 0; i < contacts.length; i++)  {
    if (contacts[i].firstName !== name && !contacts[i].hasOwnProperty(prop)) {
      return "No such contact";
    }
  }
}

lookUpProfile("Akira", "likes");

console.log(lookUpProfile("Akira", "likes"));  //  ['Pizza', 'Coding', 'Brownie Points']
console.log(lookUpProfile("Kristian", "lastName"));  //  Vos
console.log(lookUpProfile("Sherlock", "likes"));  //  ['Intriguing Cases', 'Violin']
console.log(lookUpProfile("Harry", "likes"));  //  ['Hogwarts', 'Magic', 'Hagrid']
console.log(lookUpProfile("Bob", "number"));  //  No such contact
console.log(lookUpProfile("Bob", "potato"));  //  No such contact
console.log(lookUpProfile("Akira", "address"));  //  No such property
```


### Generate Random Fractions with JavaScript

Random numbers are useful for creating random behavior.

JavaScript has a Math.random() function that generates a random decimal number between 0 (inclusive) and 1 (exclusive). Thus Math.random() can return a 0 but never return a 1.

Note: Like Storing Values with the Assignment Operator, all function calls will be resolved before the return executes, so we can return the value of the Math.random() function.

```javascript
function randomFraction() {
  return Math.random();
}

console.log(randomFraction());
```


### Generate Random Whole Numbers with JavaScript

You can generate random decimal numbers with Math.random(), but sometimes you need to generate random whole numbers. The following process will give you a random whole number less than 20:

  1. Use Math.random() to generate a random decimal number.
  2. Multiply that random decimal number by 20.
  3. Use Math.floor() to round this number down to its nearest whole number.

Remember that Math.random() can never quite return a 1, so it's impossible to actually get 20 since you are rounding down with Math.floor(). This process will give you a random whole number in the range from 0 to 19.

Putting everything together, this is what your code looks like:
```javascript
Math.floor(Math.random() * 20);
```
You are calling Math.random(), multiplying the result by 20, then passing the value to Math.floor() to round the value down to the nearest whole number.

```javascript
function randomWholeNum() {
  return Math.floor(Math.random() * 10);
}

console.log(randomWholeNum());
```


### Generate Random Whole Numbers within a Range

You can generate a random whole number in the range from zero to a given number. You can also pick a different lower number for this range.

You'll call your minimum number min and your maximum number max.

This formula gives a random whole number in the range from min to max. Take a moment to read it and try to understand what this code is doing:
```javascript
Math.floor(Math.random() * (max - min + 1)) + min
```

```javascript
function randomRange(myMin, myMax) {
  return Math.floor(Math.random() * (myMax - myMin + 1)) + myMin;
}

console.log(randomRange(0, 10));
```


### Use the parseInt Function

The parseInt() function parses a string and returns an integer. Here's an example:
```javascript
const a = parseInt("007");
```
The above function converts the string 007 to the integer 7. If the first character in the string can't be converted into a number, then it returns NaN.

```javascript
function convertToInteger(str) {
  return parseInt(str);
}

convertToInteger("56");

console.log(convertToInteger("56"));  //  56
console.log(convertToInteger("77"));  //  77
console.log(convertToInteger("JamesBond"));  //  NaN
```


### Use the parseInt Function with a Radix

The parseInt() function parses a string and returns an integer. It takes a second argument for the radix, which specifies the base of the number in the string. The radix can be an integer between 2 and 36.

The function call looks like:
```javascript
parseInt(string, radix);
```
And here's an example:
```javascript
const a = parseInt("11", 2);
```
The radix variable says that 11 is in the binary system, or base 2. This example converts the string 11 to an integer 3.

```javascript
function convertToIntgr(str) {
  return parseInt(str, 2)
}

convertToIntgr("10011");

console.log(convertToIntgr("10011"));  //  19
console.log(convertToIntgr("111001"));  //  57
console.log(convertToIntgr("JamesBond"));  //  NaN
```


### Use the Conditional (Ternary) Operator

The conditional operator, also called the ternary operator, can be used as a one line if-else expression.

The syntax is a ? b : c, where a is the condition, b is the code to run when the condition returns true, and c is the code to run when the condition returns false.

The following function uses an if/else statement to check a condition:
```javascript
function findGreater(a, b) {
  if(a > b) {
    return "a is greater";
  }
  else {
    return "b is greater or equal";
  }
}
```
This can be re-written using the conditional operator:
```javascript
function findGreater(a, b) {
  return a > b ? "a is greater" : "b is greater or equal";
}
```

```javascript
function checkEqual(a, b) {
  return a == b ? "Equal" : "Not Equal"; 
}

checkEqual(1, 2);

console.log(checkEqual(1, 2));  //  Not Equal
console.log(checkEqual(1, 1));  //  Equal
console.log(checkEqual(1, -1));  //  Not Equal
```


### Use Multiple Conditional (Ternary) Operators

In the previous challenge, you used a single conditional operator. You can also chain them together to check for multiple conditions.

The following function uses if, else if, and else statements to check multiple conditions:
```javascript
function findGreaterOrEqual(a, b) {
  if (a === b) {
    return "a and b are equal";
  }
  else if (a > b) {
    return "a is greater";
  }
  else {
    return "b is greater";
  }
}
```
The above function can be re-written using multiple conditional operators:
```javascript
function findGreaterOrEqual(a, b) {
  return (a === b) ? "a and b are equal" 
    : (a > b) ? "a is greater" 
    : "b is greater";
}
```
It is considered best practice to format multiple conditional operators such that each condition is on a separate line, as shown above. Using multiple conditional operators without proper indentation may make your code hard to read. For example:
```javascript
function findGreaterOrEqual(a, b) {
  return (a === b) ? "a and b are equal" : (a > b) ? "a is greater" : "b is greater";
}
```

```javascript
function checkSign(num) {
  return (num === 0) ? "zero"
    : (num > 0) ? "positive"
    : "negative";
}

checkSign(10);

console.log(checkSign(10));  //  positive
console.log(checkSign(-12));  //  negative
console.log(checkSign(0));  //  zero
```


### Use Recursion to Create a Countdown

In a previous challenge, you learned how to use recursion to replace a for loop. Now, let's look at a more complex function that returns an array of consecutive integers starting with 1 through the number passed to the function.

As mentioned in the previous challenge, there will be a base case. The base case tells the recursive function when it no longer needs to call itself. It is a simple case where the return value is already known. There will also be a recursive call which executes the original function with different arguments. If the function is written correctly, eventually the base case will be reached.

For example, say you want to write a recursive function that returns an array containing the numbers 1 through n. This function will need to accept an argument, n, representing the final number. Then it will need to call itself with progressively smaller values of n until it reaches 1. You could write the function as follows:
```javascript
function countup(n) {
  if (n < 1) {
    return [];
  } else {
    const countArray = countup(n - 1);
    countArray.push(n);
    return countArray;
  }
}
console.log(countup(5));
```
The value [1, 2, 3, 4, 5] will be displayed in the console.

At first, this seems counterintuitive since the value of n decreases, but the values in the final array are increasing. This happens because the push happens last, after the recursive call has returned. At the point where n is pushed into the array, countup(n - 1) has already been evaluated and returned [1, 2, ..., n - 1].

```javascript
function countdown(n){
  if (n < 1) {
    return [];
  } else {
    const countArray = countdown(n - 1);
    countArray.unshift(n);
    return countArray;
  }
}

console.log(countdown(5));  //  [5, 4, 3, 2, 1]
```


### Use Recursion to Create a Range of Numbers

Continuing from the previous challenge, we provide you another opportunity to create a recursive function to solve a problem.

We have defined a function named rangeOfNumbers with two parameters. The function should return an array of integers which begins with a number represented by the startNum parameter and ends with a number represented by the endNum parameter. The starting number will always be less than or equal to the ending number. Your function must use recursion by calling itself and not use loops of any kind. It should also work for cases where both startNum and endNum are the same.

```javascript
function rangeOfNumbers(startNum, endNum) {
  if (startNum > endNum) {
    return [];
  } else {
    const countArray = rangeOfNumbers(startNum, endNum - 1);
    countArray.push(endNum);
    return countArray;
  }
};

console.log(rangeOfNumbers(1, 5));  //  [1, 2, 3, 4, 5]
console.log(rangeOfNumbers(6, 9));  //  [6, 7, 8, 9]
console.log(rangeOfNumbers(4, 4));  //  [4]
```