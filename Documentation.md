# Canvas functions
## newCanvas
```javascript
function newCanvas(width, height){}
```
Create the canvas where the application will be executed.  
- **args**: ``width`` and ``height`` of the canvas, in px.

## background
```javascript
function background(r, b, g){}
```
Set the color of the background of the canvas.
- **args**: ``r``, ``b``, ``g``: respectively red, blue and green value (0-255).  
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