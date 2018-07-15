In a template file (html) or a content file (blog post, blog page), you can use the fizzyblog template engine to modify the generated content.

# Template files
Located in the `templates` source directory, the template files contain HTML with python expressions that are evaluated when you generate the blog.

## Required files
- `base.html`: common base for 
## Default optional files

# Syntax
## Evaluate Python with ${}
`${expr}` evaluates the python expression `expr` and inserts its result.

The python expression can be any python3 code that returns a result. Before being inserted, the result is transformed to a string by `str(result)`

## Evaluate Python in loop with §{::}
`§{iterable:vname:expr}` evaluates `expr` for each element of `iterable`, storing the current element in a variable named after the value of `vname`.

You can also execute python statements before evaluating each element by inserting them after `vname` like this:
```java
§{iterable:vname;statement_1;statement_2;statement_3:expr}
```
## Evaluate a file with @{}
`@{file}` evaluates a template file with the current python scope. The filename musn't contain the colon character `:` otherwise the engine thinks that it's a loop (see below). If the specified name doesn't end with `.html` this extension is automatically appended.

## Evaluate a file in loop with @{::}
`@{iterable:vname:file}` evaluates a template file for each element of `iterable`, storing the current element in a variable named after the value of `vname`.

You can of course execute python statements before each element, as before:
```java
@{iterable:vname;statement_1;statement_2;statement_3:file}
```