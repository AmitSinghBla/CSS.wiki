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

# The BEM Naming Convention
Block Element Modifier
BEM attempts to divide the overall user interface into small reusable components.
Lets understand with an example.
1. The stick-man represents a component, such as a **Block** of design.
(In the real world, this ‘block’ could represent a site navigation, header, footer, or any other block of design.)
2. Ideal class name for this component would be stick-man.
```
.stick-man {    }
```
3. For instance, the stick-man has a head, two gorgeous arms, and feet. The head , feet, and arms are all **Elements** within the component.
```
.stick-man__head {    }
```
```
.stick-man__arms {    }
```
```
.stick-man__feet {    }
```
4. What if the stick-man was **Modified** and we could have a blue or a red stick- man? 
```
.stick-man--blue {    }
```
```
.stick-man--red {    }
```
5. This time the element has been **Modified**. Now, we have stick-men of different head sizes.
The .stick-man represents the Block , .stick-man__head the element.
```
.stick-man__head--small {   }
```
```
.stick-man__head--big {   }
```