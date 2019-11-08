The call stack in javascript is an integral and essential part of the language that can help us debug and understand how JS 'reads' our app.js file.


A call stack is like a to -do list of function invocations. 
In the order of last in - First out or LIFO for short.
the last in to be added to the call stack is the first thing to be read.

Whenever we invoke a function the details of the invocation are saved to the top of the stack (pushed to the top).
Whenever a function returns the information about the invocation is taken off the top of the stack (popped off of the top.