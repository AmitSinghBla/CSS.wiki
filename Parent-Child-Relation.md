All elements in an HTML document can be both parents and children, except for the _**body**_ which can only be a parent.
A div can be a child of the body or another div. A paragraph, heading, or other element can also be a child of the body or another div.

# Example
HTML:
```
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
```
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
    color: purple;
}
.mydiv .mytext{
    color: green;
}
```
<img width="370" alt="image" src="https://github.com/AmitSinghBla/CSS/assets/73498711/adb4b26f-f837-449a-a2d0-35a3432b15f2">

