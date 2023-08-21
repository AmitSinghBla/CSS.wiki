All elements in an HTML document can be both parents and children, except for the _**body**_ which can only be a parent.
A div can be a child of the body or another div. A paragraph, heading, or other element can also be a child of the body or another div.

# Example 1
HTML:
```html
<html>
    <head>
        <title>Parent and child elements</title>
        <link rel="stylesheet" href="theme.css" type="text/css"/>
    </head>
    <body>
        <p>This text is not inside a div</p>
        <div>
        <p>This text is within a div</p>
            <p class="a">ayushi</p>
        </div>
        <div class="mydiv">
            <p>This text is within a div with a class</p>
            <p class="mytext">This text has a class and is within a div with a class</p>
        </div>
    </body>
</html>
```
CSS:
```css
p{
    color: blue;
}
div p{
    color: red;
}
div .a {
    background-color: yellow;
    color: black
}
.mydiv p{
    color: black;
}
.mydiv .mytext{
    color: yellow;
}
div p.mytext{
    background-color: red
}

```
<img width="221" alt="image" src="https://github.com/AmitSinghBla/CSS/assets/73498711/553af69e-75ac-42eb-b84c-9422fda007c9">



# Example 2
HTML:
```html
<html>
    <head>
        <title>Parent and child elements</title>
        <link rel="stylesheet" href="theme.css" type="text/css"/>
    </head>
     <body>
      <div>
        <p class="first">1st PARAGRAPH</p>
        <p class="second">2nd PARAGRAPH</p>
      </div>
    </body>
</html>
```
CSS:
```css
div {
  background: grey;
  margin: 2rem;
  outline-style: dashed;
  padding: 10px;
}

div p.first {
  background: pink;
  color: black;
  outline-style: solid;
  font-family: sans-serif;
}

div p.second {
  background: lightblue;
  color: green;
  font-family: cursive;
}
```
<img width="371" alt="image" src="https://github.com/AmitSinghBla/CSS/assets/73498711/69e37ad5-c9a4-428f-b7c9-6948fe83c1f2">



