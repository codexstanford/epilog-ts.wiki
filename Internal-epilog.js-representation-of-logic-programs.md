# epilog.js Expression Internal Representation Specification

This page contains a specification of the internal Epilog representation of its expressions/language constructs.

The epilog.js functions [read](http://epilog.stanford.edu/documentation/epilogjs/readdata.php) and [readdata](http://epilog.stanford.edu/documentation/epilogjs/readdata.php) parse strings and return objects in the interpreter's internal representation for Epilog expression.

Epilog expressions can be [Constants](###Constant), [Terms](###Term), [Atoms](###Atom), [Literals](###Literal), [Rules](###Rule), [Definitions](###Definition), or [Operations](###Operation).

### readdata Output
An array with 0 or more elements. Each element is the internal representation of an Epilog expression. If the input is not a syntactically valid string of Epilog expressions, returns the empty array.

### read Output
The internal epilog.js representation of the first Epilog expression in the input. If the input is not a syntactically valid Epilog expression, returns the string `'error'`.

## Epilog Expression Types and their representations
### Constant
A constant is represented as a string. Symbols, constructors, and predicates are all constants.

**Example:** The predicate `p` is represented as the string `'p'`.

### Term 
Terms can be symbols, variables, or [Compound Terms](###Compound-Term).
Symbols and variables are represented as strings.

**Example:** The variable `X` is represented as the string `'X'`.

### Compound Term
Compound Terms are represented as arrays, where the first element is the constructor and the subsequent elements are the arguments.

**Example:** The compound term `f(a, g(b))` is represented as the array `['f', 'a', ['g', 'b']]`.


### Atom
Atoms are represented as arrays, where the first element is the predicate and the subsequent elements are the arguments.

**Example:** The atom `p(X, a)` is represented as the array `['p', 'X', 'a']`

### Literal
Literals can be [Atoms](###Atom) or negated atoms. 

A negated atom is represented as a two-element array where the first element is the string `'not'` and the second element is an atom.

**Example:** The negated atom `~p(X, a)` is represented as the array `['not', ['p', 'X', 'a']]`

### Rule
Rules have a few possible representations.
1. A rule for a boolean predicate without a body and no parentheses in the head is represented as a string.
2. A rule without a body and with parentheses in the head is represented as an array where the first argument is the predicate and the subsequent elements are the arguments.
3. A rule with a body is represented as an array where the first element is the string `'rule'`, the second element is the head of the rule, and the subsequent elements are the subgoals of the rule.

**Example 1:** The rule `always_true` is represented as the string `'always_true'`.

**Example 2a:** The rule `p(a)` is represented as the array `['p', 'a']`.
**Example 2b:** The rule `p()` is represented as the array `['p']`.

**Example 3:** The rule `q(X) :- p(X)` is represented as the array`['rule', ['q', 'X'], ['p', 'X']]`.

**Caveat:** We assume `rule` is not used as a predicate constant. This is because read returns the same output when passed e.g. either `'rule(a(b), p)'` or `'a(b) :- p'`.

### Definition

### Operation