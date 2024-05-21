# What is a Javascript Runtime Environment?
  A runtime environment is where your program will be executed. JavaScript code may be executed in one of two runtime environments:
1.	a browser’s runtime environment (like [Chrome](https://www.google.com/chrome/), or [Firefox](https://www.mozilla.org/en-US/firefox/))
2.	the Node runtime environment
In each of these environments, different data values and functions are available, and these differences help distinguish front-end applications from back-end applications.
•	Front-end JavaScript applications are executed in a browser’s runtime environment and have access to the window object.
•	Back-end JavaScript applications are executed in the Node runtime environment and have access to the file system, databases, and networks attached to the server.

# Is JavaScript Interpreted or Compiled ?

JavaScript is an interpreted language, and to understand this, it’s important to clarify the concepts of interpreters, compilers, and JIT (Just-In-Time) compilers:

•	**Interpreter**: An Interpreter directly executes instructions written in a programming or scripting language without previously converting them to an object code or machine code.

•	**Compiler**: A compiler takes an entire program and converts it into object code which is typically stored in a file. The object code is also referred as binary code and can be directly executed by the machine after linking. 

•	**JIT compiler**: A JIT compiler first converts the whole code to byte code and then uses the compiler at runtime to convert the code into machine-readable code. JIT compiler helps in faster execution.

•	console.log("Hello");
•	for(var i = 0;i<4;i++) {
•	    console.log(hello);
•	}


**Output**: We can see the interpreter behavior in the above code example, here first Hello is printed at the console and then an error is reported. This output strongly supports the fact that JavaScript is an interpreted language.

**Note** : JavaScript code is being executed line by line because of the parsing phase but the whole code is compiled at once to convert it to machine-readable code before execution. This shows that JavaScript is a Just-In-Time compiled language that uses an interpreter in its first phase.

# JavaScript Code Execution
JavaScript is a synchronous  and single-threaded language. To know behind the scene of how JavaScript code gets executed internally, we have to know something called Execution Context and its role in the execution of JavaScript code.

**Execution Context**: Everything in JavaScript is wrapped inside Execution Context, which is an abstract concept (can be treated as a container) that holds the whole information about the environment within which the current JavaScript code is being executed.
Now, an Execution Context has two components and JavaScript code gets executed in two phases.

•	**Memory Allocation Phase**: In this phase, all the functions and variables of the JavaScript code get stored as a key-value pair inside the memory component of the execution context. In the case of a function, JavaScript copied the whole function into the memory block but in the case of variables, it assigns undefined as a placeholder.

•	**Code Execution Phase**: In this phase, the JavaScript code is executed one line at a time inside the Code Component (also known as the Thread of execution) of Execution Context. 

# Closure in JavaScript
JavaScript closure is a feature that allows inner functions to access the outer scope of a function.

**Example 1:**

function Test() {

    let b = 1;
    function inner() {
        return b;
    }
    return inner;
}

let get_func_inner = Test();
 
console.log(get_func_inner()); // 1

console.log(get_func_inner());

console.log(get_func_inner());


**Example 2: **

function Test(outer_arg) {
 
    function inner(inner_arg) {
        return outer_arg + inner_arg;
    }
    return inner;
}

let get_func_inner = Test(5);
 
console.log(get_func_inner(4)); // 

console.log(get_func_inner(3));

# Lexical Scoping:
A function scope’s ability to access variables from the parent scope is known as lexical scope.

# 10 Effective Techniques to Optimize Your JavaScript Code

1.	**Minimize HTTP Requests**: One of the most important ways to optimize your JavaScript code is to reduce the number of HTTP requests. This can be achieved by minimizing the size of your code, concatenating files, and compressing your JavaScript files.

**Before Optimization:**

<!-- Multiple CSS files -->

<link rel="stylesheet" href="styles/reset.css">


<link rel="stylesheet" href="styles/main.css">


<link rel="stylesheet" href="styles/normalize.css">

<!-- Multiple JavaScript files -->

<script src="scripts/utils.js"></script>

<script src="scripts/main.js"></script>

<script src="scripts/animations.js"></script>

**After Optimization:**
<!-- Combined and Minified CSS -->

<link rel="stylesheet" href="styles/all.min.css">

<!-- Combined and Minified JavaScript -->

<script src="scripts/all.min.js"></script>

2.	Avoid Global Variables: Global variables can cause conflicts and make your code harder to maintain. To avoid this issue, you should use local variables instead of global variables whenever possible.

  // **Bad example: using global variables **
const name = 'John'; 
  
function sayHello() { 
    console.log(`Hello, ${name}!`); 
} 
  
//** Good example: using local variables **
function sayHello(name) { 
    console.log(`Hello, ${name}!`); 
} 
  
const name = 'John'; 
sayHello(name);


3.	**Use Asynchronous Loading.**
4.	**Use Proper Data Structures**: Using the proper data structures can improve the performance of your JavaScript code. For example, using an array instead of an object can improve the performance of your code when accessing elements.

// Bad example: using an object for a list of elements 
const elements = { 
    'element1': {}, 
    'element2': {}, 
    'element3': {} 
}; 
  
// Good example: using an array for a list of elements 
const elements = [ 
    {}, 
    {}, 
    {} 
];

5.	**Optimize Loops**: Optimizing loops can improve the performance of your JavaScript code by reducing the number of iterations. This can be achieved by breaking out of the loop early or by using a more efficient loop structure.

// Bad example: using a for loop with unnecessary iterations 
const items = ['item1', 'item2', 'item3', 'item4']; 
  
for (let i = 0; i < items.length; i++) { 
    console.log(items[i]); 
} 
  
// Good example: using a for...of loop 
const items = ['item1', 'item2', 'item3', 'item4']; 
  
for (const item of items) { 
    console.log(item); 
}


6. **Avoid String Concatenation**: String concatenation can be slow and inefficient, so you should avoid using it whenever possible. This can be achieved by using template literals or array joins.

// Bad example: using string concatenation 
const firstName = 'John'; 
const lastName = 'Doe'; 
const fullName = firstName + ' ' + lastName; 
  
// Good example: using template literals 
const firstName = 'John'; 
const lastName = 'Doe'; 
const fullName = `${firstName} ${lastName}`;

7.	**Use a JavaScript Compiler**: Using a JavaScript compiler can improve the performance of your JavaScript code by converting it into more efficient code. This can be achieved by using tools such as Babel, TypeScript, and Closure Compiler.

// Original code 
function greet(name) { 
    console.log(`Hello, ${name}!`); 
} 
  
greet('John'); 
  
// Compiled code with Closure Compiler 
function a(b) { 
    console.log('Hello, ' + b + '!'); 
} 
a('John');


8.	**Avoid unnecessary code**
9.	**Use strict modes**


# What is stack overflow in Javascript?
**What is the call stack?**
Through the call stack, the interpreter keeps track of any functions that are called when the script is executed. The way through which the call stacks work is pretty simple. It follows these steps:

1.	When the script calls a function, it is added to a call stack by the interpreter, after which it resumes executing that function.


2.	When the function’s execution is finished, the interpreter removes (pops) it from the stack and continues executing the script.
     
function welcome(){ 
    hi(); 
}
function hi(){ 
    console.log("Hey there, welcome!"); 
}

welcome();//... More JS code.

**An important note**: When the script runs, the global execution context function denoted by main() or global() is added to the call stack.

![image](https://github.com/sravanthimendu14/js/assets/155073505/c6dec09e-8959-4916-a0c7-e8974b70fc6b)


# What is Stack overflow?

The call stack has a maximum size assigned. Stack Overflow occurs when the number of function calls added to the stack increases the stack’s maximum limit (the call stack has a maximum size). A classic example to cause such a situation is Recursion. Recursion is a process in which a function calls itself until a terminating condition is found.

function recursion(){ 
    recursion(); //a function calling itself 
}

recursion();

# What is Heap memory?
All the varaibles and functions are stored in a memory which is nothing but a heap memory.
It is similar to Call stack , where it stores in a order of function calls.

**Advantages of heap memory:**
•	Heap doesn’t have any limit on memory size.
•	It allows you to access variables globally.
•	Garbage collection runs on the heap memory to free the memory used by the object.

**Disadvantages of heap memory:**
•	It takes too much time to execute compared to the stack.
•	Memory management is more complicated in heap memory as it is used globally.

# ES6 features
1.	Arrow Functions
2.	Object Literals
3.	let and const
4.	Template Literals
5.	Destructuring
6.	Spread Operator

# ES7 Features
1.	Array Includes
2.	Exponential Operator

# ES8 Features
1.	Async/Await
2.	Object.values() / Object.entries()


# ES9 Features
1.	Rest/Spread Properties
























