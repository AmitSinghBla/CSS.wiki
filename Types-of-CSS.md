# Inline CSS
An inline CSS is used to apply a unique style to a single HTML element. It uses the style attribute of an HTML element.
```html
<!DOCTYPE html>
<html>
<body>

<h1 style="color:blue">A Blue Heading</h1>
<p style="color:blue;font-size:200%">The quick brown fox jumped over the lazy dog.</p>
<p style="color:red;">A red paragraph.</p>

</body>
</html>
```

In React:

```javascript
function MyComponent(){

return <div style={{ color: 'blue', lineHeight : 10, padding: 20 }}> Inline Styled Component</div>

}
```

```javascript
const cardStyles = {
bio: {
    marginLeft: 10,
  },
  userName: {
    fontWeight: "bold",
  },
};
function userCardComponent(){
<div style={cardStyles.bio}>
          <p style={cardStyles.userName}>Desmond Nyamador</p>
          <p>I just learned an easy way to style React Components</p>
</div>
}
```

# Internal CSS
An internal CSS is used to define a style for a single HTML page. An internal CSS is defined in the head section of an HTML page, within a style element.
```html
<!DOCTYPE html>
<html>
<head>
<style>
body{background-color: powderblue;}
h1{color: blue;}
p{color: red;}
</style>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>

```
# External CSS
An external style sheet is used to define the style for many HTML pages. To use an external style sheet, add a link to it in the <head> section of each HTML page.
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```
style.css
```css
body {
  background-color: powderblue;
}
h1 {
  color: blue;
}
p {
  color: red;
}
```