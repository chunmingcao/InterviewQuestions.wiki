## Why it is not advised to use innerHTML in JavaScript  

The correct answer is that in certain situations you should use innerHTML, and in other situations you should use appendChild. Here's when to use innerHTML or appendChild:

Use innerHTML when you're setting text inside of an HTML tag like an anchor tag, paragraph tag, span, div, or textarea.

Use appendChild() If you're trying to add new DOM elements inside of another DOM element.

## Difference between Node object and Element object?  
A node is the generic name for any type of object in the DOM hierarchy. A node could be one of the built-in DOM elements such as document or document.body, it could be an HTML tag specified in the HTML such as <input> or <p> or it could be a text node that is created by the system to hold a block of text inside another element. So, in a nutshell, a node is any DOM object.

An element is one specific type of node as there are many other types of nodes (text nodes, comment nodes, document nodes, etc...).

And then, some Node objects are also Element objects.  Element inherits from Node.  Element objects actually represents the objects as specified in the HTML file by the tags such as <div id="content"></div>. The Element class define properties and methods such as attributes, id, innerHTML, clientWidth, blur(), and focus().

## prototype based vs. class based inheritance   
Later OO languages wanted to be able to use static type checking, so we got the notion of a fixed class set at compile time. In the open-class version, you had more flexibility; 

Creation by copying. Creating new objects from prototypes is accomplished by a simple operation, copying, with a simple biological metaphor, cloning. Creating new objects from classes is accomplished by instantiation, which includes the interpretation of format information in a class. Instantiation is similar to building a house from a plan. Copying appeals to us as a simpler metaphor than instantiation.

Examples of preexisting modules. Prototypes are more concrete than classes because they are examples of objects rather than descriptions of format and initialization. These examples may help users to reuse modules by making them easier to understand. A prototype-based system allows the user to examine a typical representative rather than requiring him to make sense out of its description.

Support for one-of-a-kind objects. Self provides a framework that can easily include one-of-a-kind objects with their own behavior. Since each object has named slots, and slots can hold state or behavior, any object can have unique slots or behavior. Class-based systems are designed for situations where there are many objects with the same behavior. There is no linguistic support for an object to possess its own unique behavior, and it is awkward (think Singleton pattern) to create a class that is guaranteed to have only one instance. Self suffers from neither of these disadvantages. Any object can be customized with its own behavior. A unique object can hold the unique behavior, and a separate "instance" is not needed.

Elimination of meta-regress. No object in a class-based system can be self-sufficient; another object (its class) is needed to express its structure and behavior. This leads to a conceptually infinite meta-regress: a point is an instance of class Point, which is an instance of metaclass Point, which is an instance of metametaclass Point, ad infinitum. On the other hand, in prototype-based systems an object can include its own behavior; no other object is needed to breathe life into it. Prototypes eliminate meta-regress.

## delete property, undeletable  

Compare this code1:

  somevar = 5;
  delete window.somevar;
  alert(typeof somevar) //=> undefined, so deleted
to this code:

  var somevar = 5;
  delete window.somevar;
  alert(typeof somevar) //=> number, so NOT deleted

http://stackoverflow.com/questions/2492123/pro-javascript-programmer-interview-questions-with-answers  

The this keyword is an implicit parameter to every function, which will either be the global window object, the instance that the function was called on, or the first parameter passed to call or apply.
The this object will refer to a normal Javascript object; its properties have no scope.

## In JavaScript, what is the difference between var x = 1 and x = 1? Answer in as much or as little detail as you feel comfortable.  
Novice JS programmers might have a basic answer about locals vs globals. Intermediate JS guys should definitely have that answer, and should probably mention function-level scope. Anyone calling themselves an "advanced" JS programmer should be prepared to talk about locals, implied globals, the window object, function-scope, declaration hoisting, and scope chains. Furthermore, I'd love to hear about [[DontDelete]], hoisting precedence (parameters vs var vs function), and undefined.  

Another good question is to ask them to write a sum() function that accepts any number of arguments, and returns their sum. Then, ask them to use that function (without modification) to sum all the values in an array. They should write a function that looks like this:

function sum() {
  var i, l, result = 0;
  for (i = 0, l = arguments.length; i < l; i++) {
    result += arguments[i];
  }
  return result;
}
sum(1,2,3); // 6
And they should invoke it on your array like this (context for apply can be whatever, I usually use null in that case):

var data = [1,2,3];
sum.apply(null, data); // 6  

## Progressive Enhancement.    

Progressive Enhancement consists of the following core principles:

basic content should be accessible to all browsers
basic functionality should be accessible to all browsers
sparse, semantic markup contains all content
enhanced layout is provided by externally linked CSS
enhanced behavior is provided by [[Unobtrusive JavaScript|unobtrusive]], externally linked JavaScript
end user browser preferences are respected


## Basic JS programmming 

Scope of variable  
What is Associative Array? How do we use it?  

## OOPS JS  

Difference between Classic Inheritance and Prototypical Inheritance    
What is difference between private variable, public variable and static variable? How we achieve this in JS?  
How to add/remove properties to object in run time?  
How to achieve inheritance ?    
How to extend built-in objects?  
Why extending array is bad idea?  

## DOM and JS  
Difference between browser detection and feature detection
DOM Event Propagation  
Event Delegation  
Event bubbling V/s Event Capturing  

## Misc  
Graceful Degradation V/s Progressive Enhancement

## Private variables vs. Static variables 
var Person = (function() {

    var _name; // so called 'private variable'

    function Person(name) {
        _name = name;
    }

    Person.prototype.kill = function() {
        console.log(_name + ' has been shot');
    };

    return Person;
})();

var paul = new Person('Paul');
paul.kill();


var Klass = function () {
    var private = 3;
    this.privileged = function () { return private; };
};

## selector cache - using selector cache to avoid requery  

              // antipattern
		$('.list-item').click(function () {
			$('.photo').hide();
		});
		// preferred
		var $photo;
		// prefix the cache with $ to help identify it as a selector cache later
		$('.list-item').click(function () {
			$photo = $photo || $('.photo');
			$photo.hide();
	        });
		// References
		// http://ejohn.org/blog/learning-from-twitter/

Event capturing

When you use event capturing

               | |
     ---------------| |-----------------
     | element1     | |                |
     |   -----------| |-----------     |
    |   |element2  \ /          |     |
    |   -------------------------     |
    |        Event CAPTURING          |
    -----------------------------------
the event handler of element1 fires first, the event handler of element2 fires last.

Event bubbling

When you use event bubbling

               / \
     ---------------| |-----------------
     | element1     | |                |
     |   -----------| |-----------     |
     |   |element2  | |          |     |
     |   -------------------------     |
     |        Event BUBBLING           |
     -----------------------------------
 the event handler of element2 fires first, the event handler of element1 fires last.

eventTarget.addEventListener(type,listener,[,useCapture]);

## Scope  
Javascript uses scope chains to establish the scope for a given function. There is typically one global scope, and each function defined has its own nested scope. Any function defined within another function has a local scope which is linked to the outer function. It's always the position in the source that defines the scope.

An element in the scope chain is basically a Map with a pointer to its parent scope.

When resolving a variable, javascript starts at the innermost scope and searches outwards.

## for in loop  
    var dictionary = {
        "cats": [1,2,3,4,5], 
        "dogs": [6,7,8,9,10]
    };

    var keys = [];
    for (var key in dictionary) {
      if (dictionary.hasOwnProperty(key)) {
        keys.push(key);
      }
    }

## Why is extending native objects a bad practice?  
When you extend an object, you change its behaviour.

Changing the behaviour of an object that will only be used by your own code is fine. But when you change the behaviour of something that is also used by other code there is a risk you will break that other code.

## fallback function, browser detection vs feature detection  

## Event delegation  
 Event delegation allows you to avoid adding event listeners to specific nodes; instead, the event listener is added to one parent. That event listener analyzes bubbled events to find a match on child elements. 
 
Event bubbling provides the foundation for event delegation in browsers. Now you can bind an event handler to a single parent element, and that handler will get executed whenever the event occurs on any of its child nodes (and any of their children in turn). This is event delegation.
So what's the benefit?
This is absolutely fantastic for web apps with event handlers bound to many elements, where new elements are dynamically created and/or removed in the DOM. With event delegation the number of event bindings can be drastically decreased by moving them to a common parent element, and code that dynamically creates new elements on the fly can be decoupled from the logic of binding their event handlers.

Another benefit to event delegation is that the total memory footprint used by event listeners goes down (since the number of event bindings go down). It may not make much of a difference to small pages that unload often (i.e. user's navigate to different pages often). But for long-lived applications it can be significant. There are some really difficult-to-track-down situations when elements removed from the DOM still claim memory (i.e. they leak), and often this leaked memory is tied to an event binding. With event delegation you're free to destroy child elements without risk of forgetting to "unbind" their event listeners (since the listener is on the ancestor). These types of memory leaks can then be contained (if not eliminated, which is freaking hard to do sometimes. IE I'm looking at you).

## slice() vs splice()  

    var x = [14, 3, 77];
    var y = x.slice(1, 2);
    console.log(x);          // [14, 3, 77]
    console.log(y);          // [3]

    var x = [14, 3, 77]
    var y = x.splice(1, 2)
    console.log(x)           // [14]
    console.log(y)           // [3, 77]

## Memory  

By using simple procedures: This is well know that new keyword indicates allocation. Wherever possible you can try to reuse the same object by each time by adding or modifying properties. This is also called recycling of object

In case of Arrays, assigning [] is often used to clear array, but you should keep in mind that it also creates a new array and garbages the old one. To reuse the same block you should use arr.length = 0 This has the same effect but it reuses the same array object instead of creating new one.

In case of functions: Sometimes our program needed to call a specific function more time or on certain intervals by using setInterval or setTimeout.

ex: setTimeout(function() { doSomething() }, 10);
You can optimize the above code by assigning the function to a permanent variable rather than spawning each time at regular intervals.

    ex : var myfunc = function() { doSomething() }
    setTimeout(myfunc, 10);

## Associative Arrays  
Many programming languages support arrays with named indexes.
Arrays with named indexes are called associative arrays (or hashes).
JavaScript does not support arrays with named indexes.
In JavaScript, arrays always use numbered indexes.  

If you use a named index, JavaScript will redefine the array to a standard object.
After that, all array methods and properties will produce incorrect results.

The Difference Between Arrays and Objects
In JavaScript, arrays use numbered indexes.  
In JavaScript, objects use named indexes.

Avoid new Array()
var points = new Array(40, 100);  // Creates an array with two elements (40 and 100)
var points = new Array(40);       // Creates an array with 40 undefined elements !!!!!

## What will be the output of code below?
      var salary = "1000$";

     (function () {
          console.log("Original salary was " + salary);

          var salary = "5000$";

          console.log("My New Salary " + salary);
     })();
The output would be undefined, 5000$.

## What is function hoisting in JavaScript? 
In JavaScript, variable and functions are hoisted. Let's take function hoisting first. Basically, the JavaScript interpreter looks ahead to find all variable declarations and then hoists them to the top of the function where they're declared. For example:

     foo(); // Here foo is still undefined 
          var foo = function foo(){ 
          return 12; 
     };

## What is the difference between the function declarations below?

      var foo = function(){ 
         // Some code
      }; 
      function bar(){ 
         // Some code
      };
The main difference is the function foo is defined at run-time whereas function bar is defined at parse time. 
https://www.codementor.io/javascript/tutorial/21-essential-javascript-tech-interview-practice-questions-answers


What will be the output of the code below?

 // NFE (Named Function Expression 
 var foo = function bar(){ return 12; };
 typeof bar(); 