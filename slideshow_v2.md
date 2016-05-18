#Slideshow V2

There is a v1 of the slide show that only works with buttons and changing the display property, for this we'll make some improvements to get a better experience.

##Problem
Complete a slideshow project with specific requirements to practice and learn more.

##Background
Previously we made a [version1](https://github.com/amicavi/Slide-Show) that only have a frame with images and two buttons, the movements were controlled with the display property and it hadn't special effects.

##Constrains

- The buttons.
	- Needs to be hidden and make transitions effect when the mouse is over the 	  image.
	- They will show at the sides and over of the images.
- The reel of images.
	- Needs to be hidden and make transitions effect.
	- It'll have its own buttons.
	- When the user press one of the images, the main image needs to change to be 	  the same as the image selected.
	- It should look as an infinite carousel
- The descriptional text box.
	- Each image must have its own description, and the text needs to change to 	  coincide with the one that is in the main display.

##Hypothesis
If I develop a slideshow with this specifications, I will learn more about how to modularize a problem, also I will practice to understand more the way that javascript works.

##Solution proposal
We can divide the project in the following modules to discover the things that I need to learn or solve:

#### Modules breakdown to discover the solution.

###### 1. The image area

* How to do the slide effects?

```
            +------------------+
            |                  |
            |                  |
            |                  |
            +------------------+     
```

###### 2. In the buttons

* How to dissapear and appear the buttons when the mouse is over?
 	- How to superimpose the buttons over the images?
	- How to make a transition effect?
	- What div do I need to select to apply the transition?
* How to control the images with the buttons?



```
          +--------+      +--------+
          |        |      |        |
          |   /    |      |   \    |
          |  /     |      |    \   |
          |  \     |      |    /   |
          |   \    |      |   /    |
          |        |      |        |
          +--------+      +--------+   
```

###### 3. Reel of images

* How to do the reel?
* How to slide and hide when the mouse isn't over?
	- What div do I need to select to apply the transition?
* How to do the lazy load in the images?
* How control the images in the main frame with the reel?

```
         +----------------------------------------+
         | +----+   +----+   +----+   +----+   +--|
   <---  | |    |   |    |   |    |   |    |   |  |  -->
         | +----+   +----+   +----+   +----+   +--|
         +----------------------------------------+      
```

###### 4. Text Div

* How to change the content text that corresponds to each image?
* How to hide the other texts while they not be showing?

```
         +-------------------------------------+
         | Lorem Ipsum                         |
         | ad his scripta blandit partiendo,   |
         | eum fastidii accumsan euripidis in, |
         | eum liber hendrerit an              |
         +-------------------------------------+
```

#### Assembly proposed

About the **The image area**
We can control it moving its position letting all the images in a div container.

About the **buttons and thumbnails actions when the mouse is over**
By using transition styles property and overflow hidden in the containers, we can hide the buttons and the thumbnails to show them when the user pass the mouse over the image of the slide show, and just let visible the main frame and the text box.

The buttons will go from the sides into the center and the reel of thumbnails will go from down to up, being overlay of the image.

**View when the mouse isn't over:**

```
         +-------------------------------------+
         |                                     |
         |                                     |  
         |                                     |  
         |                                     |
         |                                     |
         |                                     |
         +-------------------------------------+
         | Lorem Ipsum                         |
         | ad his scripta blandit partiendo,   |
         | eum fastidii accumsan euripidis in, |
         | eum liber hendrerit an              |
         +-------------------------------------+ 
```

**View when the mouse is over:**

```
         +-------------------------------------+
         |                                     |
         |  /                                \ |  
         |  \                                / |  
         |                                     |
         +-+-----------------------------------+
         | |   |   |   |   |   |   |   |   |   |
         +-------------------------------------+
         | Lorem Ipsum                         |
         | ad his scripta blandit partiendo,   |
         | eum fastidii accumsan euripidis in, |
         | eum liber hendrerit an              |
         +-------------------------------------+                   
```

About the **Overlaying objects**: We can use the z-index and control theirs positions.

About the **Reel of thumbnails**: Controling their left position and applying transitions we can make the effect to look like an infinite carousel, also by using a variable that match the images we can show which is pressed.

About the **Text description for each image**: by using a variable (the same that we use in the reel) that match the image with the text we can show the right one.

### Theory of Operation

In this version the user have 4 options to make some action in the slideshow (also one of this option have anoter 2 option within) and while the user do not click something the slide show will work alone.

```
                  +--------------------+
                  |  Get images in an  |
                  |  array, give them  |
                  |  a counter number  |
                  |  into a variable   |
                  +---------+----------+
                            |
                  +---------v----------+
                  |  The user pass the |
                  |     mouse over     |
                  +---------+----------+
                            |
                  +---------v----------+
                  | Appears the control|
                  | arrows and the reel|
                  |   of small images  |
                  +----+-----------+---+
                       |           |    
       +---------------v---+   +---v---------------+
       | buttons control   |   |   Reel of images  |
       +--+-------+--------+   +------+---------+--+
          |       |                   |----+    |
 +--------v-+  +--v-------+   +-------v--+ | +--v-------+
 | the user |  | the user |   | the user | | | the user |
 |  press   |  |  press   |   |  select  | | |   press  |
 |  left    |  |  right   |   |  one of  | | |  one of  |
 |  button  |  |  button  |   |    the   | | |    the   |
 +----+-----+  +-----+----+   |  images  | | |  arrows  |
      |              |        +----+-----+ | |  control |
 +----v-----+  +-----v----+        |       | +-----+----+
 | substract|  |add pixels|   +----v-----+ |       |  
 |  pixels  |  | from the |   | the main | | +-----v----+
 | from the |  |   right  |   |  image   | | | the reel |
 |  right   |  | position |   |  change  | | |  moves   |
 | position |  |  of the  |   |  making  | | | depending|
 |  of the  |  | container|   |   match  | | |  of the  |
 | container|  +-----+----+   | with the | | | selecting|
 +-----+----+        |        |selecting | | |  button  |
       |             |        |   image  | | +-----+----+       
       |             |        | using the| |       |
       |             |        | specific | +-------+ 
       |             |        |   number | 
       |             |        |   in a   |          
       |             |        | variable |
       |             |        +-----+----+   
       |             |              |        
       +-------------+--------------+         
                     |
                     +---------+                     
                               |
                     +---------v----------+              
                     |  The number in the |              
                     |  counter variable  |              
                     |       change       |                                                
                     +---------+----------+ 
                               |
                   +-----------v------------+
                   |  The main image at the |     
                   |  principal frame change|     
                   +-----------+------------+
                               |
                     +---------v----------+              
                     | The content in the |
                     |   text box change  |
                     | matching with the  |
                     |   number at the    |
                     |  counter variable  |     
                     +----------+---------+  
                                |
                     +----------v---------+
                     |  The process start | 
                     |        again       |
                     +----------+---------+
            ^                   |                   ^
            |                   |                   |
            +-------------------+-------------------+
``` 

## Functional specification

#### Initial state
It shows the main frame image container and the text box.

#### Transitions on
When the user pass the mouse over the frame image container it appears (with transitions styles) the sides buttons and the bottom reel of thumbnails options.

#### Options after user actions
- ###### if the user press one of the buttons
This affect the rigth position of the main container and change the number of the counter variable that also indicates the text that must be displayed.

- ###### If the user select one of the images at the reel of images
This change the number of the counter variable that also indicates the text and the image that must be displayed.

#### Transitions off
When the user remove the mouse to don't be over the image the buttons and the reel of thumbnails will make a transition style to be hidden.

## Technical spec

### Modules breakdown

#### Main frame
There will be a list of items (`li`) that contains images, all with `display: inline` and `float: left` properties to set them one beside the other in horizontal way:

```
+-------------------------------+
|  window                       |
|      +---------------------------------------+
|      | +-----------------------------------+ |
|      | |        |        |        |        | |
|      | |  image |  image | image  | image  | |
|      | |        |        |        |        | |
|      | +--------+--------------------------+ |
|      +---images-container--------------------+
|                               |
+-------------------------------+
```

To only see one of the images, One `div` container of all the list items (including the `ul` tag) will set the dimensions of the frame, that will be the same of one independent image (because we'll use all the images with the same dimensions) and also will `hide the overflow` to avoid to show more than one (as the effect of an old movie reel, one frame at the time)

```
+-----------------------------------+
| Window                            |
|       +---ul-container----+       |
|       |                   |       |
|       |                   |       |
|       |       image       |       |
|       |                   |       |
|       |                   |       |
|       +-------------------+       |
|                                   |
|                                   |
+-----------------------------------+
```

#### Main buttons
When we press one of the buttons (right or left) it will affect the `position: right` of the `ul` container, that contains all the images, and it will move dependind of the position that already have.

First it will get all the images as an array and set the variable that will control the position of the images like the following example:

```
VAR container = get the ul tag that contains the main images;
var position = we start with 0 because is the current position;
```

- ###### When the user press the right button:
It will read if the container can move to the right if there still images (the following example is with 400px width images so the extreme right position is 1200), if is not images it will reset to the first one that is 0 position:

```
FUNCTION rightButton
	IF position is >= 0 and <= 1200 
		add 400 to the position variable
    	set THIS value to the ul tag container
	ELSE 
		reset the position of the variable to = 0
		set THIS value to the ul tag container
```

- ###### for the left button:
It will read if the container can move to the left if there still images (the following example is with 400px width images, so the extreme left position is 1600), if is not images it will reset to the extreme left position:

```
function leftButton() {
	IF position is >= 400 and <= 1600
		substract 400 to the position variable;
    	set THIS value to the ul tag container
	ELSE
		Reset the position variable to the extreme left = 1600;
    	set THIS value to the ul tag container
```

#### Overlay
To make the overlay effect for the buttons and the reel of thumbnails, we will use the style properties:

```
    z-index: 2;
    position: relative;
```

Also their `ul` container and the `li` images must have the `position: relative;` property, and we'll set the positions of the elements with the `left` and `right` position.

#### Transitions
For right and left buttons we'll set the style transitions for each one and with theirs CSS browser prefixes.


```
  #left-button {
      POSITION: RELATIVE;
      LEFT: the pixels that we need to move;

      transition: all .2s ease;
      -PREFIX-: all .2s ease;
  }

  #right-button {
      POSITION: RELATIVE;
      LEFT: the pixels that we need to move;

      transition: all .2s ease;
      -PREFIX-: all .2s ease;
  }
  }
```

For the reel of thumbnails, it will have a similar style configuration, but in this case we'll affect the `top position` instead of left.

Now, to make all the element move we need to select the `div` container of the `ul` tag with the images and apply the `hover` effect we'll select they sibling with a specific class like the example below:


```
#divContainer ~ buttons and reel siblengs:hover {
	make the transitions
}
```

```
 #mainFrame ~ .control-options
```
The before selector means that it will aply the style properties to All `.control-options` `class` elements that are siblings of a `#mainFrame` `id` element.

#### Reel of thumbnails
To make possible the reel of images movement, we'll have a div with divs inside, that will contain the thumbnails. 

```
  <div id='image_container'>
      <div id='image_one' class='images'><img src="image1.gif"></div>
      <div id='image_two' class='images'><img src="image2.gif"></div>
      <div id='image_three' class='images'><img src="image3.gif"></div>
      <div id='image_four' class='images'><img src="image4.gif"></div>
      <div id='image_five' class='images'><img src="image5.gif"></div>
  </div>
```

And to make them move like an infinite carousel:

** 1. First we'll set the left position and get the value to convert it to a number, like the following example: **


* After the DOM is loaded, we set the left position.

```
document.addEventListener("DOMContentLoaded", function () {
	document.getElementById('image_one').style.left   = '0px';
	document.getElementById('image_two').style.left   = '0px';
	document.getElementById('image_three').style.left = '0px';
	document.getElementById('image_four').style.left  = '0px';
	document.getElementById('image_five').style.left  = '0px';
  });
```

* After, we set the variables for each image and get their values:

```
	var firstLeft, secondLeft, thirdLeft, fourthLeft, fifthLeft;
	var firstInter, secondInter, thirdInter, fourthInter, fifthInter;
	
	firstLeft  = document.getElementById('image_one').style.left;
	secondLeft = document.getElementById('image_two').style.left;
	thirdLeft  = document.getElementById('image_three').style.left;
	fourthLeft = document.getElementById('image_four').style.left;
	fifthLeft  = document.getElementById('image_five').style.left;
```

* And finally we get the values and convert them to numbers (we need one variable for each image because it will have differents positions)

```
	firstInter  = parseInt(firstLeft.split('px')[0]);
	secondInter = parseInt(secondLeft.split('px')[0]);
	thirdInter  = parseInt(thirdLeft.split('px')[0]);
	fourthInter = parseInt(fourthLeft.split('px')[0]);
	fifthInter  = parseInt(fifthLeft.split('px')[0]);
```

** 2. Once we have the values for each image, when the user press one of the reel buttons it will change this values, reading first the actual value and then setting again, like the examples below that just apply to one image (note: if the image is at the beggining it will set the last value for the specific image, taking into consideration that the with of the images is 204px): **

```
	if (firstInter == 0) {
		firstLeft = 816 + 'px';
		setFirstLeft(firstLeft);
	}else if(firstInter > 0){
		firstLeft = (firstInter - 204) + 'px';
		setFirstLeft(firstLeft);
	};
	
	function setFirstLeft (position) {
		document.getElementById('image_one').style.left = position;
		console.log('set first position');
	}
```
```
              - 240px     - 240px     - 240px     - 240px

+---------+ +---------+ +---------+ +---------+ +---------+
|         | |         | |         | |         | |         |
|firstLeft| |  <--+   | |  <--+   | |  <--+   | | <---+   |
|         | |         | |         | |         | |         |
+-----+---+ +---------+ +---------+ +---------+ +---------+     ^
      |                                                         |
      |                                                         |
      +---------------------------------------------------------+

                       + 816px


```

** 3. And finally to make the desire effect, we will apply a transition style property:

```
.images {
	left: 0px;
	transition: left .3s ease;
    -moz-transition: left .3s ease-in;
    -webkit-transition: left .3s ease-in;
    -o-transition: left .3s ease-in;
    -ms-transition: left .3s ease-in;
}
```

#### Text box
To get the match between the display image and his text description, we set a variable that knows the image that is in the specific position and depending on this it will change the text.

First we have the variable, that will add one number or substract dependind on the activated buttons (for the reel it will set the number depending on the right position in his container):

```
var counter = 1;
console.log(counter);
```

And then depending os the number of the variable it will change the text:

```
function changeText (number) {
	switch(number){
		case 1 :
		box.innerHTML = "<p>First text</p>";
		break;
		case 2 :
		box.innerHTML = "<p>Second text</p>";
		break;
		case 3 :
		box.innerHTML = "<p>Third text</p>";
		break;
		case 4 :
		box.innerHTML = "<p>Fourth text</p>";
		break;
		case 5 :
		box.innerHTML = "<p>Fifth text</p>";
		break;
	}
}
```

#### Lazy load images

This is an specification that will help to load the document faster.
we'll load the images after the document is loaded, and for that we'll use `<img>` tags with `data atributes`, indicating the src of each image.

```
	<img data-src="marvel-heroes/marvel.jpg" alt="">
	<img data-src="marvel-heroes/avengers.jpg" alt="">
	<img data-src="marvel-heroes/Deadpool.jpg" alt="">
	<img data-src="marvel-heroes/ironman.jpg" alt="">
	<img data-src="marvel-heroes/thor.jpeg" alt="">
```

Affter that, we will set an `event listener` that will action the `function loop` that will apply the `img src`.

```
document.addEventListener("DOMContentLoaded", function setImage () {
		var i = 0;
		var image = document.getElementsByTagName("img");
	
		function myLoop(){                 
		    var imageSrc = image[i].dataset.src;
		    image[i].src = imageSrc;
		    i++;                     
		    if (i < image.length) {   
		      myLoop();             			    
		    }                       		
		}
		
		myLoop(); 
}
```

### Dependencies
![](https://s-media-cache-ak0.pinimg.com/originals/df/58/82/df5882f9656dcc2ae991e02e19bced6c.jpg)

### Operating ranges

- It will work just with specific number of images images and tex descriptions.
- If one of the images is changed, it is necessary to change his data attribute.
- The text can't be too big.

### Execution flow

```
+-------------+-----------------+-----------------+--------------+----------------+-------------------+
|   Window    |   User          |   Main images   |   Text Box   |                |    Counter        |
|             |  Actions        |     frame       |              |  Transition    |   Variables       |
|             |                 |                 |              |                |                   |
+-------------+-----------------+-----------------+--------------+----------------+-------------------+
|                                                                                                     |
| The DOM                        The lazy load                                                        |
| content is+----------------->  charge the images  The first text                                    |
| loaded    +--------------------------------------> content is                                       |
|                                                   loaded                                            |
| It shows                                             +                                              |
| the first  <-----------------------------------------+                                              |
| image and                                                       The transitions                     |
| his text                                                        are activated                       |
|     +       The user pass                                       and shows the                       |
|     +-----> the mouse over +--------------------------------->  buttons and reel                    |
|                                                                       +                             |
| It shows                                                              |                             |
| the overlay  <--------------------------------------------------------+                             |
| buttons and                                                                                         |
| reel                                                                                                |
+-----------------------------------------------------------------------------------------------------+

```

When the user press one of the **main frame buttons**

```
+-----------------------------------------------------------------------------------------------------+
|                                                                                                     |
|                                             USE CASE ONE                                            |
|                                                                                                     |
+-------------+-----------------+-----------------+--------------+----------------+-------------------+
|   Window    |   User          |   Main images   |   Text Box   |                |    Counter        |
|             |  Actions        |     frame       |              |  Transition    |   Variables       |
|             |                 |                 |              |                |                   |
+-------------+-----------------+-----------------+--------------+----------------+-------------------+
| It shows                                                                                            |
| the overlay                                                                                         |
| buttons and                                                                                         |
| reel                                                                                                |
|    + +        The user         The images move                                      The counter     |
|    | |        clicks on the    to the left, because +---------------------------->  variable-adds   |
|    | +------> right main  +--->it adds pixels to    +                               one number      |
|    |          button           the right position                                        ^          |
|    |                                                                                     |          |
|    |          The user left                       The text box                           |          |
|    |          the hover area  <---------------+  change to match   <---------------------+          |
|    |               +                             with the variable                                  |
|    |               |                                 number                                         |
|    |               |                                                                                |
|    |               |                                                                                |
|    |               |                                            The transition    The Itahideithe   |
|    |               |                                            is activaterd    +-->abuttonsdtood  |
|    |               +------------------------------------------> and this hide +-> this hide the     |
|    |                                                            the buttonshi   ilsel with thumbna  |
|    |                                                                                                |
|    |                                                                                                |
|    |            The user         The images move                                                    |
|    +----------> clicks on the    to the left                                       The variable     |
|                 left main   +--> because it   +---------------------------------->-subtracts-one    |
|                 button           subtract pixels                                   number of its    |
|                                  for the right                                     value            |
|                                  position                                                ^          |
|                                                    The text box                          |          |
|                 The user left                     change to match  <---------------------+          |
|                 the hover area  <---------------+ with the variable                                 |
|                    +                                  number                                        |
|                    |                                                                                |
|                    |                                                                                |
|                    |                                            The transition    The Itahideithe   |
|                    |                                            is activaterd    +-->abuttonsdtood  |
|                    +------------------------------------------> and this hide +-> this hide the     |
|                                                                 the buttonshi   ilsel with thumbna  |
|                                                                                                     |
|                                                                                                     |
+-----------------------------------------------------------------------------------------------------+

```

When the user press one of the **thumbnails in the reel**.

```
+-----------------------------------------------------------------------------------------------------+
|                                                                                                     |
|                                             USE CASE TWO                                            |
|                                                                                                     |
+-------------+-----------------+-----------------+--------------+----------------+-------------------+
|   Window    |   User          |   Main images   |   Text Box   |                |    Counter        |
|             |  Actions        |     frame       |              |  Transition    |   Variables       |
|             |                 |                 |              |                |                   |
+-------------+-----------------+-----------------+--------------+----------------+-------------------+
| It shows                                                                                            |
| the overlay                                                                                         |
| buttons and                                                                                         |
| reel                                                                                                |
|     +                                                                             The variable      |
|     |         Clicks in                                                           change to the     |
|     +-------> one of the +------------------------------------------------------> specific number   |
|               thumbnails                                                          of the image      |
|                                                                                       +  +          |
|                                                        +------------------------------+  |          |
|                                                        |                                 v          |
|                                                        v                          It, activate a    |
|                                                  The text change                  function to read  |
|                                                  to match with                    this number and   |
|                                                  the variable                     match it with the |
|                                                  number                           specific right    |
|               Removes the       The main image                                    position for the  |
|               mouse for         change its                                        main frame        |
|               the main   <-----+right position                                            +         |
|               frame             to match with    <----------------------------------------+         |
|                +                the one that the                                                    |
|                |                function indicates                                                  |
|                |                +---------------+                                                   |
|                |                |This functions |                                                   |
|                |                |only works when|                                                   |
|                |                |the user press |                                                   |
|                |                |one of the     |                                                   |
|                |                |thumbnails     |                                                   |
|                |                +---------------+                                                   |
|                |                                              Hides the main                        |
|                |                                              buttons and the                       |
|                +--------------------------------------------> reel of thumbnails                    |
|                                                                                                     |
|                                                                                                     |
+-----------------------------------------------------------------------------------------------------+

```


### Test cases

- The buttons and the reel appears in transitions when the mouse is over the main frame image?
- The images go to the next when the right main button is pressed?
- The images go to the previous when the left main button is pressed?
- The text always match with the showed image in the main frame?
- The image in the main frame match with the one that was selected in the reel of thumbnails?
- When one of the reel's buttons are pressed, the reel moves to the correct direction?
- If the mouse isn't over the main frame image, the main buttons and the reel of thumbnails are hiden?