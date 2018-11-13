Let ```A``` be an alphabet of characters.

## Abstract Syntax
```
E = A, EE, E|E, E*
```

## Concrete Systax
```
E = A, EE, E|E, E*, (E)
```

## Examples

```
L(a) = {a}
L(a|b) = {a, b}
L(ab) = {ab}
L(a*) = {e, a, aa, aaa, aaaa, . . .}
```
## Abbreviations

```
a? = e | a
a+ = aa*
a{1,2} = a|aa
```
