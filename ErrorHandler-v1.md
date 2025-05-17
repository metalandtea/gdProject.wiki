# Error Handler

## Introduction
This Module is the core module that all unit testing and logic is going to use. In it's current state, an error will lead to force stop, but soft implementations will be added in the future.

## Structure
The Error Handler is set up to be able to create multiple error handlers for separate systems. If one wishes to use it as a global error handler, that is fine too, but this extends the capabilities out towards multiple domains if needed. The Error handler is a constructor which will return a struct.
```js
error_system = new ErrorHandler(_name);
```
These are the useful contents of the `ErrorHandler` struct :
```js

errors = [];

static function errorCreate();
static function throwSoftError(_err_code);
static function throwError(_err_code);

static function errorNameToCode(_name);
```

## Functions

These are the functions you can use, with their implementations.

### `errorCreate(_name, _desc)`

`errorCreate(_name, _desc)` takes two parameters and creates Errors from them. It also returns their respective error_code in the system. The error structs are added to the `errors` array like so, where `error_sys` is the system created with `new ErrorHandler(_name)`:

```js
error_sys.errorCreate("Test 0", "Test Description 0"); // null = 0;
test1_code = error_sys.errorCreate("Test 1", "Test Description 1"); // test1_code = 1;
error_sys.errorCreate("Test 2", "Test Description 2"); // null = 2;
```

### `throwSoftError(_err_code)`

`throwSoftError(_err_code)` will print the error information to the console without exiting the program: 

```js
error_sys.throwSoftError(0) // This will SOFTLY throw the error attached to the error code 0
```

### `throwError(_err_code)`

Will force stop runtime and throw a runtime error with the error code, or will throw `__internalErrorOutOfRange__` if the error code does not exist in the error handler:
```js
error_sys.throwError(0) // This will throw the error attached to the error code 0
```
This is an example of throwing the error with a custom error:

![Screenshot 2025-05-17 052942](https://github.com/user-attachments/assets/abb958b4-52b2-4fc7-b551-b538a45fe9b9)

### `errorNameToCode(_name)`
`errorNameToCode(_name)` takes a name and attempts to get the code from it. If it succeeds, it will return the error code, but if it fails, it will throw `__internalErrorNotFound__`:

```js
error_sys.throwError(error_sys.errorNameToCode("Test Error")) // will throw the error IF an error with the name "Test Error" exists.
```


