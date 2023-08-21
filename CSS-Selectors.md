# element Selector
The element selector selects HTML elements based on the element name.
Here, all <p> elements on the page will be center-aligned, with a red text color: 
```css
// will be inside style tag of html
p {
  text-align: center;
  color: red;
}
```

# id Selector
The id selector uses the id attribute of an HTML element to select a specific element. To select an element with a specific id, write a hash (#) character, followed by the id of the element. 
The CSS rule below will be applied to the HTML element with id="para1": 
```css
#para1 {
  text-align: center;
  color: red;
}
```

# class Selector
The class selector selects HTML elements with a specific class attribute. To select elements with a specific class, write a period (.) character, followed by the class name.
All HTML elements with class="center" will be red and center-aligned: 
```css
.center {
  text-align: center;
  color: red;
}
```
You can also specify that only specific HTML elements should be affected by a class.
In this example only <p> elements with class="center" will be red and center-aligned: 
```css
p.center {
  text-align: center;
  color: red;
}
```
HTML elements can also refer to more than one class.
In this example the <p> element will be styled according to class="center" and to class="large": 
```html
<p class="center large">This paragraph refers to two classes.</p>
```

# Universal Selector
The universal selector (*) selects all HTML elements on the page.
```css
* {
  text-align: center;
  color: blue;
}
```

# Grouping Selector
The grouping selector selects all the HTML elements with the same style definitions.
```css
h1 {
  text-align: center;
  color: red;
}

h2 {
  text-align: center;
  color: red;
}

p {
  text-align: center;
  color: red;
}
```
It will be better to group the selectors, to minimize the code.
```css
h1, h2, p {
  text-align: center;
  color: red;
}
```

