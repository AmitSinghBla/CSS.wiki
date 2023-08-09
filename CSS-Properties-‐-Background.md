# Background
## background-color
```
body {
  background-color: lightblue;
}
```
### Transparency
opacity can be : 1, 0.6, 0.3, 0.1
```
div {
  background-color: green;
  opacity: 0.3;
}
```

## background-image
```
body {
  background-image: url("paper.gif");
}
```

## background-repeat
By default, the background-image property repeats an image both horizontally and vertically.
To repeat the image horizontally:
```
body {
  background-image: url("gradient_bg.png");
  background-repeat: repeat-x;
}
```

### background-repeat: no-repeat
Show the background image only once:
```
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
}
```
## background-attachment
Specify that the background image should be fixed:
```
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: fixed;
}
```
The background image should scroll with the rest of the page:
```
body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: scroll;
}
```

