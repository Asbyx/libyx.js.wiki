# Canvas functions
## newCanvas
```javascript
function newCanvas(width, height){}
```
Create the canvas where the application will be executed.  
- **args**: ``width`` and ``height`` of the canvas, in px.

## run
Starting point of an application. When called, the function ``app`` will be called at the desired framerate.
```javascript
function run(app, framerate){}
```  
- **args**: ``app`` root function of your application. *Must have no arguments or default arguments*  
``framerate`` desired: ``app`` will be called every 1000/``framerate``ms

## background
```javascript
function background(r, g, b){}
```
Set the color of the background of the canvas.
- **args**: ``r``, ``g``, ``b``: respectively red, green and blue value (0-255).  
Filling only the ``r`` value results in setting the background with a grey value

## clear
```javascript
function clear(){}
```
Clear the canvas, i.e. erase everything.


# Useful functions
## log
```javascript
function log(text){}
```
Shorter syntax for ``console.log(text)``.

# Drawing functions
## fill
```javascript
function fill(r, g, b, a){}
```
Set the color of the next shape drawn using rgba.
- **args**: ``r``, ``g``, ``b``, ``a``: respectively red, green, blue and alpha canal value (0-255).  

## rectCenter
```javascript
function rectCenter(arg) {}
```
Change the center of the next rectangle drawn, i.e. the location of (x, y) relative to the rectangle.
- **args**: "TR", "TL", "BR", "BL" or "C" (i.e. Top-Right, Top-Left, Bottom-Right, Bottom-Left, Center)

## rect
```javascript
function rect(x, y, width, height) {}
```
Draw a rectangle in the canvas.
- **args**: ``(x, y)`` coordinates of the rectangle  
``width``, ``height`` of the rectangle, in px

## circle
```javascript
function circle(x, y, radius) {}
```
Draw a circle in a canvas.
- **args**: ``(x, y)`` coordinates of the circle, ``radius`` of the circle 


## line
```javascript
function line(x, y, xf, yf) {}
```
Draw a line in the canvas.
- **args**: ``(x, y)`` coordinates of the start of the line  
``(xf, yf)`` coordinates of the end of the line

## textSize
```javascript
function textSize(n) {}
```
Change the font size of the next text which will be written.
- **args**: ``n``: size, number

## text
```javascript
function text(text, x, y, font) {}
```
Write text on the canvas.
- **args**: ``text``, to be written at coordinates ``(x, y)``.  
``font``: font style, by default is "Arial"

# Images
## newImage
```javascript
function newImage(src) {}
```
Load an image.  
- **args**: ``src``: path to the images  
- **returns**: the image loaded  

## drawImage
```javascript
function drawImage(i, x, y, s1, s2, r, center) {}
```  
Draw the image in canvas.  
- **args**: ``i`` the image to draw  
``(x, y)`` coordinates  
``s1``, ``s2``: scales for the width and the height, respectively (default: 1)  
``center``: boolean, indicates whether the image should be drawn with (x, y) as its center (default: false)  

### Example:
```javascript
let img = newImage("path/to/image.png");
drawImage(img, 10, 20, 1.5, 1, 0, true);
//-> the center of img will be drawn at coordinates (10, 20), with its width scaled by 1.5
```






# Keyboard functions
## isKeyDown
```javascript
function isKeyDown(key) {}
```  
Check whether the given key is down (currently pressed).
- **args**: ``key``: key to check (for arrows, the name of the keys are "Up", "Down", "Left" or "Right", for the spacebar it is "Space")  
- **returns** boolean

## isKeyPressed and isKeyReleased
**Thoses functions must be implemented in your application in order to be used.**  
The way they work is the following: when a key is pressed (or released), the library calls ``isKeyPressed(key)`` (or ``isKeyReleased(key)``)  
If no function is implemented, the application ignores it, else it executes the defined function.  
### Example:
```javascript
function main(){
	requestAnimationFrame(main); //do not delete this line, it allow the canvas to be updated every frame
	background(0);
}


function isKeyPressed(key){
	if(key === "Space"){
		fill(255);
		textSize(40);
		text("Space bar pressed ! ", 10, 50);
	}
}

function isKeyReleased(key){
	if(key === "Space"){
		fill(255);
		textSize(10);
		text("Space bar released !", 10, 80);
	}
}
```  

# Vector
Class describing a 2D Vector.
```javascript
let v = new Vector(x, y);
```  
## magnitude  
Returns the magnitude of the vector.  
```javascript
let magnitude = v.magnitude();
``` 

## setMagnitude
Set the magnitude of the vector while keeping its angle.  
```javascript
v.setMagnitude(n);
```  
- **args**: ``n`` new magnitude  


## angle  
Returns the angle of the vector.  
```javascript
let angle = v.angle();
```  


## setAngle
Set the angle of the vector.  
```javascript
v.setAngle(a);
```  
- **args**: ``a`` new angle, in radian






# Hitboxs calculation
## dist
Return the distances between two points.
```javascript
function dist(x1, y1, x2, y2) {}
```  
- **args**: ``(x1, y2)`` coordinates of the first point  
``(x2, y2)`` coordinates of the second point

## areCircleColliding
Return true if the circles are colliding.
```javascript
function areCircleColliding(c1x, c1y, c1r, c2x, c2y, c2r) {}
```  
- **args**: ``(c1x, c1y)`` coordinates of the first circle, ``c1r`` the radius of the first circle  
``(c2x, c2y)`` coordinates of the second circle, ``c2r`` the radius of the second circle    
- **returns** ``true`` if the circles are colliding.  


## areRectsColliding
Return true if the rectangle are colliding.  
```javascript
function areRectsColliding(ul1x, ul1y, br1x, br1y, ul2x, ul2y, br2x, br2y) {}
```  
- **args**: ``(ul1x, ul1y)`` coordinates of the top-left corner of the first rectangle  
``(br1x, br1y)`` coordinates of the bottom-right corner of the first rectangle  
``(ul2x, ul2y)`` coordinates of the top-left corner of the second rectangle  
``(br2x, br2y)`` coordinates of the bottom-right corner of the second rectangle  
- **returns** ``true`` if the rectangles are colliding. 


## isPointInRect
Return true if the point is in the rectangle.
```javascript
function isPointInRect(px, py, rx, ry, rw, rh) {}
```  
- **args**: ``(px, py)`` coordinates of the point  
``(rx, ry)`` coordinates of the top-left corner of the rectangle  
``rw`` and ``rh``, respectively the width and the height of the rectangle  


# Other
## random
Return a random number between a (included) and b (excluded).
```javascript
function random(a, b, isInt) {}
```  
- **args**: ``a`` lower bound, included  
``b`` upper bound, excluded  
``isInt`` true if the ask number should be an integer, false otherwise (default: false)



