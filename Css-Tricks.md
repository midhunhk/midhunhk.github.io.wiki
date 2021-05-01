Centering a div
===============
```html
<div class="parent">
	<div>
</div>
```
```css
.parent{
	display: grid;
	place-content:center;
	height: 100vh;
}
```
2nd method
```css
.content{
	width:100%;
	height:100vh;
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