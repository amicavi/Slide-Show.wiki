#Transitions

We have an slishow, now we would like to apply some effects to hide the buttons when the mouse isn't over the image in the viewport.

##Background
We have an slideshow that works changing the position of a div, and 2 butons in both sides of the viewport of the slider, we would like to hide the buttons and show them when the mouse is over the viewport. 

##Problem
How to hide the buttons of a slider using transitions?


##Constrains
- The buttons must to be showed only when the mouse is over the viewport of the slideshow, otherwise must be hidden.
- The buttons must be one on each side and over the images.
- When the buttons are shown must be overlie to viewport.
- The buttons must make a linear transition from outside to inside of the viewport when the mouse is over, and the opposite when the user removed the mouse.
- The buttons can't have effects when they are pressed.

##Hypothesis
By changing the horizontal position to the buttons with transition style properties, and we can apply this property to their container, which in turn give this element overflow:hidden style.

##Solution proposal
We can divide the project in the following modules to discover the things that I need to solve:

#### Modules breakdown to discover the solution.

###### Elements

##### 

###### 1. Transitions

* How to dissapear and appear the buttons when the mouse is over?
 	- How to superimpose the buttons over the images?
	- How to make a transition effect?
	- What div do I need to select to apply the transition?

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
About the **Overlaying objects**: We can use the z-index and control theirs positions.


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

#### Transitions off
When the user remove the mouse to don't be over the image the buttons and the reel of thumbnails will make a transition style to be hidden.

### Modules breakdown

#### Overlay
To make the overlay effect for the buttons and the reel of thumbnails, we will use the style properties:

```
    z-index: 2;
    position: relative;
```

Also their `ul` container and the `li` images must have the `position: relative;` property, and we'll set the positions of the elements with the `left` and `right` position.

For the container, we'll use the `flex` property of display, and we'll `hide` the `overflow` letting to the container as the frame control, in which we'll apply the transition effect.

#### Transitions
To make the transitions we'll select the container as the element in which we'll apply the `hover` selector and we'll affect the `left` postion of the buttons and the `top` position of the reel, also we will use the `transition` effect to make the movement effect, with the speed curve as `linear` to have the same speed from start to end, also we'll apply 2 seconds as the timing for this effect, and last but not less important, we'll use the prefixes to make them work in all the browsers.

We can see an example below:


```
 #container:hover > #Onebutton {
      LEFT: the pixels that we need to move;
      transition: left .2s linear;
      -PREFIX-: left .2s linear;
  }
```

```
#container:hover > #reelContainer {
	TOP: the pixels that we need to move;
    transition: top .2s linear;
    -PREFIX-: top .2s linear;
}
```

We use `>` as a selector that indicates that we want to affect the child of the div container.

## Technical spec



XXXXXXXXX

XXXXXXXXX

XXXXXXXXX

XXXXXXXXX

XXXXXXXXX

XXXXXXXXX

XXXXXXXXX



### Dependencies
![](https://s-media-cache-ak0.pinimg.com/originals/df/58/82/df5882f9656dcc2ae991e02e19bced6c.jpg)

### Operating ranges

- It will work just with specific number of images and text descriptions.
- If one of the images is changed, it is necessary to change his data attribute.
- The text can't be too big.
- All the images needs to have the same dimentions

### Execution flow

### Test cases

- The buttons and the reel appears in transitions when the mouse is over the main frame image?
- The images go to the next when the right main button is pressed?
- The images go to the previous when the left main button is pressed?
- The text always match with the showed image in the main frame?
- The image in the main frame match with the one that was selected in the reel of thumbnails?
- When one of the reel's buttons are pressed, the reel moves to the correct direction?
- If the mouse isn't over the main frame image, the main buttons and the reel of thumbnails are hiden?