# Use Hyphen Delimited Strings
If you write a lot of JavaScript, then writing variables in camel case is common practice. The problem is that this form of naming isn’t well-suited to CSS.
Do not do this:
```
.redBox {  border: 1px solid red;}
```
Instead, do this:
```
.red-box {   border: 1px solid red;}
```

Also, it is consistent with the CSS property names.          
Correct:
```
.some-class {   font-weight: 10em}
```
Wrong:
```
.some-class {   fontWeight: 10em}
```