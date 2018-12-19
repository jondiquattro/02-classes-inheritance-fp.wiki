
Notes:
Three types of inheritance
	Deligation uses the prototype chain (checks to see if it has the property and then chcks parent and so forth)
		Factory function: any function that isn't a constructor function and creates an object.
		delegation inheritance is not good for keeping state of an object because it will change evert instance of the 			object.
	Concatenataive inheritance/Cloning/Mixing - process of copying properties from one object to another (bypasses the 		prtotype chain)
	
	Functional inhertitance uses function factories and extends their properties using concatenative inheritance.
	This allows for data encapsulation and is done by wrapping private data inside a closure

	Stamps allow you to inherit private privileged methods (closures around private data) and private data (think more 		classic inheritance like in c++.

	


factory function sample:
	const proto = {
  hello () {
    return `Hello, my name is ${ this.name }`;
  }
};

const greeter = (name) => Object.assign(Object.create(proto), {
  name
});

const george = greeter('george');

const msg = george.hello();

console.log(msg);


New Keyword:
	When you use the "new" keyword it creates a new object and links it to another object and passes the new 'this' to the new object, and if the function doesnt return its own object than the new 'this' is returned.

Prototype chain:
	I find this part of JS absolutely fascinating because I am from a C++ background, that is to say I learned C++ first (not very proficient, but enough to understand oop) and the fact that javaScript uses the prtotype chain is super cool. The best example I can give is the constructor function. JavaScript has a global object and to test this you can console.log() any value and there will be properties on that Item. These properties are from the global object. One of the properties of the global object is the constructor method. Through the prototype chain every child object of main (which is every object) will have access to this constructor method (This is how you can make anything into an onject by wrapping it in curley braces {}. and every other subsequent child object will be linked to main because each one inherits the constructor through the prototype chain.

this keyword:
	Context can be passed from function to function using the call() and apply() methods and and objects this can be preserved at the time it was passed by using the bind() method.
	