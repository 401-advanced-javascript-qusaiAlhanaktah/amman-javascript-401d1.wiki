# Functional Programming
### pure function : return a value based on what was passed into it, it doesn't modify values outside of it's scope.
### Higher order functions: are treated as objects, it's operates on other functions they can take function as input or return one as output.

# Objects and Inheritance
***objects use prototype-based inheritance, described by that when methods or properties are attached to object’s prototype they become available for use on that object and its descendants. But this process often takes place behind the scenes.***
- `function()` becomes `class {}`
- `call()` becomes `extends`

# Handling Thrown Errors
### the function can throw errors.
**Un-handled errors will often crash and stop program execution, the idea is sooner the fails to make developer will find bugs and fix them.**
***the JavaScript also has a syntax for handling this try{}catch(error){}***

## System Error Cheat Sheet
* `EACCESS` - access a file without the right permissions
* `EADDRINUSE` - start a server on a PORT that is already in use
* `ECONNREFUSED` - a connection was deliberately refused by the target machine
* `ECONNRESET` - a connection was forcibly closed by a peer
* `EEXIST` - a file exists and the attempted action required that it didn’t
* `EISDIR` - an action expected to act on a file but found a directory
* `EMFILE` - too many files were open for your operating system to handle
* `ENOENT` - an action expected a file, but did not find one
* `ENOTDIR` - an action expected a directory, but found something else
* `ENOTEMPTY` - an action expected an empty directory, but found one with data in it
* `EPERM` - do something that you currently don’t have permissions to do
* `EPIPE` - write data to a connection that had been closed




