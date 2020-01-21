# Hoisting
**the function and variable get hoisted to top of our code before it runs.**
when code is executed it first organize what have written so that all definitions(var,func) are the top of function scope.

# The Call Stack
every function called is pushed onto stack in v8, the function on the top of the stack is currently executing, when func run return it's popped off a stack.
the call stack is always printed to screen when error is shown, which helps developers to trace error.

# The Callback Queue
when an asynchronous is invoked, it is pushed onto v8 call stack, then makes a call to browser/Node.js API and passes on callback.

# Javascript Promise Pattern (promises)
promises are one way to manage asynchronous actions. simler with callback promise allows you execute some code and continue.
unlike a callback the syntax feels and reads a bit more'inline'.

# File System I/O
it's a module has the a bility to create,read,update and delete files using different methods, which most of these method have synchronous and asynchronous implementations