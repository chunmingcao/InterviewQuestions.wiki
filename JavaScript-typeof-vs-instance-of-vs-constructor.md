	Use instanceof for custom types:
	var ClassFirst = function () {};
	var ClassSecond = function () {};
	var instance = new ClassFirst();
	typeof instance; // object
	typeof instance == 'ClassFirst'; //false
	instance instanceof Object; //true
	instance instanceof ClassFirst; //true
	instance instanceof ClassSecond; //false 
	Use typeof for simple built in types:
	'example string' instanceof String; // false
	typeof 'example string' == 'string'; //true

	'example string' instanceof Object; //false
	typeof 'example string' == 'object'; //false

	true instanceof Boolean; // false
	typeof true == 'boolean'; //true

	99.99 instanceof Number; // false
	typeof 99.99 == 'number'; //true

	function() {} instanceof Function; //true
	typeof function() {} == 'function'; //true
	Use instanceof for complex built in types:
	/regularexpression/ instanceof RegExp; // true
	typeof /regularexpression/; //object

	[] instanceof Array; // true
	typeof []; //object

	{} instanceof Object; // true
	typeof {}; //object
	And the last one is a little bit tricky:

	typeof null; //object

	A good reason to use typeof is if the variable may be undefined.

	alert(typeof undefinedVariable); // alerts the string "undefined"
	alert(undefinedVariable instanceof Object); // throws an exception
	A good reason to use instanceof is if the variable may be null.

	var myNullVar = null;
	alert(typeof myNullVar ); // alerts the string "object"
	alert(myNullVar  instanceof Object); // alerts "false"
	So really in my opinion it would depend on what type of possible data you are checking.

http://skilldrick.co.uk/2011/09/understanding-typeof-instanceof-and-constructor-in-javascript/

So, if you’re dealing with primitive objects, use typeof to distinguish them. Because typeof returns "function" for functions, it can also be useful for checking if an object member or a function argument is a function. If you’re working out the constructor of an object, use its constructor property. And if you’re dealing with lengthy inheritance chains, and you want to find out whether an object inherits from a certain constructor, use instanceof.