# Buttons

To practice Javascript I have been doing a Slideshow project and I achieved one that work with 2 buttons and changing the display property, but now it's time to make one more complex, that has the possibility to add images and use transition properties. 

## Background
Previously we made a [version1](https://github.com/amicavi/Slide-Show) and the buttons worked changing the display property selecting the items in an array.

## Problem
How to control the movement of a slider to show the next or previous image with buttons?

## Constrains
- The images needs to move in horizontal way.
- The images must have the same width.
- Must be one right and one left button.
- The right button needs to move the slider to the left to show the right image.
- The left button needs to move the slider to the right to show the left image.
- When the last image is showing the slider must start from the first again and inversely.


## Assumptions
- There is not specific design for the buttons.

## Hypothesis
By controling the `right position` of the image's boxes container, adding pixels when the right button is pressed or subtracting when the left is pressed. 

##Solution proposal
Knowing that all the images are in arrange horizontal, and they have the same width in the reel, then we can move the container of the images adding or substracting pixels to the right position (the same width of the images). With this we can show the images that are hidden.  

If we press the rigth button, the container will add pixels to the right position to push the container to the left.

```
 viewport
+------+------+------+------+------+------+
|      |      |      |      |      |      |
|   <--+ img  | img  | img  | img  | img  |
|      |      |      |      |      |      |
+------+------+------+------+------+------+
```

But if we press the button that is in the left, it will substract pixels to the right position to push the container to the right.

```
                                   viewport
+------+------+------+------+-------------+
|      |      |      |      |      |      |
| img  | img  | img  | img  | img  +----> |
|      |      |      |      |      |      |
+------+------+------+------+------+------+
```

To know when the container can't go further to one side because there aren't more images, we can use a script code that first get the width of one of the images, and then it multiply by the total of images that we have least one, and by using a conditional, we can tell to the cointainer that it's at the end of possible adding pixels to the right position, it will reset to go to the opposite end side. 

## Theory of Operation

Since the page is loaded, one `function` will read the width of the individual boxes and it will multiply by the number of images that it has, to know what is the extreme right position that we can add to be in the last image in the container.

Then we add event listeners to the buttons to know when these are pressed and activate one of the specific functions.

```
                    +------------+
                    |  The DOM   |
                    | is loaded  |
                    +-----+------+
                          |
                  +-------v--------+
                  |  It reads the  |
                  |  width of one  |
                  |  of the images |
                  |  and it will   |
                  |  multiply by   |
                  |   the total    |
                  |   of images    |
                  |   least one    |
                  +-------+--------+
                          |
                  +-------v--------+
                  |  It will apply |
                  |   the before   |
                  |  value to the  |
                  |  conditional   |
                  |  to indicates  |
                  |  where is the  |
                  |   last image   |
                  +---+-------+----+
                      |       |
             +--------+       +---------+
             |                          |
    +--------v--------+       +---------v--------+
    |                 |       |                  |
    | The left button |       | The right button |
    |   is pressed    |       |   is pressed     |
    |                 |       |                  |
    +-------+---------+       +---------+--------+
            |                           |
+-----------v------------+  +-----------v------------+
|    One function is     |  |    One function is     |
| activated and it will  |  | activated and it will  |
|  SUBSTRACT pixels to   |  | ADD pixels to the left |
| the right POSITION of  |  |    POSITION of the     |
| the container to move  |  |  container to move it  |
|    it to the RIGHT     |  |      to the LEFT       |
|                        |  |                        |
+----------+-------------+  +-----------+------------+
           |                            |
+----------v-------------+  +-----------v------------+
| if there isn't more to |  | if there isn't more to |
| SUBTRACT, the position |  |   ADD, the position    |
| will be reset to the   |  | will be reset to zero  |
| maximum width possible |  |                        |
| The one that allow us  |  |                        |
| to see the last image  |  |                        |
+------------------------+  +------------------------+
```

## Functional specification

##### the Images
First we get all the images contained in `li` elements that are established with a specific equal width with style.

##### Controling the rigth position
Depending of which of the buttons are pressed we control the position of the image's container to push them side by side. 

To know how many pixels are to move one step we set a variable that gets the _`width`_ of one image.

if the **rigth button** is pressed: we shoot an event that activate a funtion to add the value of the variable _`width`_ to the rigth position of the container, making the movement of this to the left.

```
 viewport
+------+------+------+------+------+------+
|      |      |      |      |      |      |
|   <--+ img  | img  | img  | img  | img  |
|      |      |      |      |      |      |
+------+------+------+------+------+------+
```

if the **left button** is pressed: we shoot an event that activate a funtion to substract the value of the variable _`width`_ to the rigth position of the container, making the movement of this to the rigth.

```
                                   viewport
+------+------+------+------+-------------+
|      |      |      |      |      |      |
| img  | img  | img  | img  | img  +----> |
|      |      |      |      |      |      |
+------+------+------+------+------+------+
```

##### Knowing the position of the last image 
To know how much we can go to the right until the last image is showed, first we need to know how many pixels we can add to the right position of the container, and we'll obtain this value getting the widht of one of the images (that it suppose to be the same in all the images) and multiply by the total least one.

```
                        Viewport
                        +-------+
+-----+-----+-----+-------------|
| img | img | img | img | last ||
|     |     |     |     | img  ||
+-----+-----+-----+-------------|
                        +-------+
+--+--+
   |                    ^
   v                    |
 width                  |
                        |
+----------+------------+
           |            |
           v            |
     Total width        |
     least one          +

```

##### Reset the values when no more images
By using a conditional we read the current right position of the image's container, (before to being modified by the buttons actions) and:

* if is in 0: It will set the extreme right allowed position (the one that shows the last image). 
* Else: It set the right position to 0.

## Technical spec

#### The elements
The images are setted in `li` that have the same dimensions, who in turn are in other container too.

```
 <div>
     <ul>
         <li><img></li>
         <li><img></li>
         <li><img></li>
         <li><img></li>
     </ul>
 </div>
```

#### Knowing the position of the last image 
First we need to waint until the DOM is loaded and then we get the width of one of the `li` elements and then we will multiply this number by the total of `li` elements that we have least one.

```
var listItems, lastImage;

document.addEventListener("DOMContentLoaded", function getExtremeRight() {
    listItems = document.getElementsByTagName("LI");
    lastImage = listItems[0].offsetWidth * (listItems.length - 1);
    alert("working1");
});
```

##### Buttons are pressed
To know when one of the buttons are pressed, we have an event Listener for each button that works when the user press them and it shoots a function that apply the changes to the position container.

```
<button id="right"><button>
<button id="left"><button>
```

```
document.getElementById("right").addEventListener("click", FUNCTION(){
    Change the container position;
});

document.getElementById("left").addEventListener("click", FUNCTION(){
    Change the container position;
});
```

##### Controling the rigth position

To move the container we set one function to each button but with an if conditional statement inside to know if there are more images to go.

* ###### Right Button 
```
FUNCTION rightButton
	IF position is >= 0 and <= lastImagePosition
		add oneItemWidth to the position variable
    	set THIS value to the ul tag container
	ELSE 
		reset the position of the variable to = 0
		set THIS value to the ul tag container
```

* ###### left Button 

```
FUNCTION leftButton() {
	IF position is >= oneItemWidth and <= lastImagePosition
		substract oneItemWidth to the position variable;
    	set THIS value to the ul tag container
	ELSE
		Reset the position variable to the extreme left = lastImagePosition;
    	set THIS value to the ul tag container
```

## Dependencies
We have 3 components in here:

**DOM elements** - depends of the stylesheet to have the desired appearance

**The style sheet** - depends for the DOM to find the elements in which will apply the style.

**The script file** - it needs to the DOM to get the elements, read the width of a single element and the length of all the elements.

## Operating ranges
- Both, the viewport and the image's containers needs to have the same measures.

## Execution flow

```
+---------------------------+---------------------------+--------------------------+
|          Model            |          View             |       Controller         |
|         (script)          |          (DOM)            |         (User)           |
+----------------------------------------------------------------------------------+
|                           |                           |                          |
|                           |    The DOM is loaded      |                          |
|                           |       and showed.         |                          |
|                           |            +----------------> Get the li elements    |
| Store the li elements     |                           |            +             |
|   as a ^ariable with  <--------------------------------------------+             |
|    an array object        |                           |                          |
|           +               |                           |  Get the first item in   |
|           +--------------------------------------------> the array and read its  |
|                           |                           |  width                   |
|   Store the width in      |                           |            +             |
|   a ^ariable with an <---------------------------------------------+             |
|    inter as a ^alue       |                           |                          |
|           +               |                           |                          |
|           +--------------------------------------------> Require the array and   |
|                           |                           |        the width         |
|                           |                           |            +             |
|                           |                           |            |             |
|                           |                           |            v             |
|                           |                           |  Multiply the width for  |
|                           |                           |     (li.length + 1)      |
|  Stores the result as     |                           |            +             |
|     a ^ariable with   <--------------------------------------------+             |
|     an inter ^alue        |                           |                          |
|            +              |                           |   Set this ^alue as a    |
|            +--------------------------------------------> limit for the mo^ement |
|                           |                           |   of the slide           |
|                           |                           |            +             |
|     Stores this limit <--------------------------------------------+             |
|                           |                           |                          |
+---------------------------+------------------------------------------------------+
|               W A I T I N G    F O R    U S E R'S    A|C T I O N S               |
+---------------------------+------------------------------------------------------+
|                           |    The user press one of  |                          |
|                           |         the buttons       |   Require the limit and  |
|                           |              +--------------> number of pixels to    |
|                           |                           |   move the container     |
| It gives the stored data  |                           |             +            |
| that is required      <---------------------------------------------+            |
|           +               |                           |                          |
|           +-------------------------------------------->Change the right position|
|                           |                           | of the image's container |
|                           |                           |             +            |
|                           |  Display the new image <----------------+            |
|                           |                           |                          |
+---------------------------+---------------------------+--------------------------+
```

## Test cases
- The images are in arrange horizontal?
- The images has its own containers that have the same measures?
- The images are contained in the same place?
- When the user press the right button, it displays the image that is on the right?
- When the user press the left button, it displays the image that is on the left?
- When we are in the last right image and the right button is pressed, it shows the first left image?
- When we are in the first left image and the left button is pressed, it shows the last right image?