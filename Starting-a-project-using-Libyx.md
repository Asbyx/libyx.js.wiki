# Setup
Clone the repository or download the libyx.js.  
In your .html, libyx must be run before the scripts which uses it.  

Your .html must include ``<canvas id="libyxCanvas"></canvas>``. This is where the application will be executed.  

# Application setup
In your script: to create the canvas, call ``newCanvas(width, height)``. Your main function (root function of your application) must call ``requestAnimationFrame(main)`` in order to update the canvas every frame. *It is better to call your main function after all the images are correctly loaded.*  
It is recommended to follow this structure for your main application:
```javascript
function main(){  
    requestAnimationFrame(main);
    clear(); //clear the canvas: if some graphical objects move, we need to erase the previous frame.
    background(bkg); //bkg a rgb value

    //Application...
}
```
