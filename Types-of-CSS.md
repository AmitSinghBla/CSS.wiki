# Inline CSS
An inline CSS is used to apply a unique style to a single HTML element. It uses the style attribute of an HTML element.
```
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
1. 
```
function MyComponent(){

return <div style={{ color: 'blue', lineHeight : 10, padding: 20 }}> Inline Styled Component</div>

}
```
2.
```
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

## Internal CSS
