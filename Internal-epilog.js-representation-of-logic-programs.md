# epilog.js Expression Internal Representation Specification

This page contains a specification of the internal Epilog representation of its expressions/language constructs.

The epilog.js functions [read](http://epilog.stanford.edu/documentation/epilogjs/readdata.php) and [readdata](http://epilog.stanford.edu/documentation/epilogjs/readdata.php) parse strings and return objects in the interpreter's internal representation for Epilog expression.

Epilog expressions can be [Constants](####Constant), [Terms](####Term), [Atoms](####Atom), [Literals](####Literal), [Rules](####Rule), [Definitions](####Definition), or [Operations](####Operation).

### readdata Output
An array with 0 or more elements. Each element is the internal representation of an Epilog expression. If the input is not a syntactically valid string of Epilog expressions, returns the empty array.

### read Output
The internal epilog.js representation of the first Epilog expression in the input. If the input is not a syntactically valid Epilog expression, returns the string `'error'`.

## Epilog Expression Types and their representations
#### Constant
A constant is represented as a string. Symbols, constructors, and predicates are all constants.

e.g. The predicate `p` is represented as the string `'p'`.

#### Term 
Terms can be symbols, variables, or [Compound Terms](####Compound-Term).
Symbols and variables are represented as strings.

e.g. The variable `X` is represented as the string `'X'`.

####Compound Term
Compound Terms are represented as arrays, where the first element is the constructor and the subsequent elements are the arguments.

e.g. The compound term `f(a, g(b))` is represented as the array `['f', 'a', ['g', 'b']]`.


####Atom
Atoms are represented as arrays, where the first element is the predicate and the subsequent elements are the arguments.

e.g. The atom `p(X, a)` is represented as the array `['p', 'X', 'a']`

####Literal
Literals can be [Atoms](####Atom) or negated atoms. 

A negated atom is represented as a two-element array where the first element is the string `'not'` and the second element is an atom.

e.g. The negated atom `~p(X, a)` is represented as the array `['not', ['p', 'X', 'a']]`

####Rule

####Definition

####Operation