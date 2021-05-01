Centering a div
===============
Given an html like this
```html
<div class="parent">
  <div> content </div
</div>
```
### Using grid
```css
.parent{
  display: grid;
  //place-content: center;
  place-items: center;
}
```
### Using Flex
```css
.parent{
  display: flex;
  justify-content: center;
  align-items: center;
}
```

Add shadow to transparent image
===============================
```css
.content img{
	filter: drop-shadow(2px 4px 8px #585858);
}
```
Smooth scrolling
================
```css
html {
	scroll-behavior: smooth;
}
```
Set image as cursor
===================
```css
.content{
	cursor: url(image.png), auto;
}
```
Set limited content in a paragraph
==================================
```css
p {
	-webkit-line-clamp: 3;
}
```