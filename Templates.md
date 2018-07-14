# Evaluate Python
In a template file (article or page), you can use:
- `${expr}` to evaluate the python expression `expr` and insert its result in the file
- `§{iterable, vname, expr}` to evaluate `expr` for each element of `iterable`, storing the current element in a variable named after the value of `vname`
- `@{iterable, vname, file}` to evaluate the content of `file ` for each element of `iterable`, storing the current element in a variable as before.

## Available functions

## Available variables