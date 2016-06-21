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
By changing the horizontal position to the buttons with transition style properties, applying this to their container, which in turn has the overflow property as hidden, we can show the buttons only when the mouse is over their container.

##Solution proposal
We can divide the project in the following modules to describe the things that I we to solve:

###### 1. Transitions

* How to dissapear and appear the buttons when the mouse is over?
 	- How to superimpose the buttons over the images?
	- How to make a transition effect?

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
**Superimposing the buttons**: We can achieve this using the position property as `relative` in the buttons and the elements that are behind these.

**Transition effect**: setting the `transition` property to a container of both buttons when the mouse is over this one.

## Theory of Operation

We have only 2 states: 
1. When the mouse is over - the buttons are showed.
2. When the mouse isn't over - the buttons aren't showed.

```
+----------------------+
| The slider is showed | <----+
+-----------+----------+      |
            |                 |
+-----------v----------+      |
|                      |      |
|  When the user pass  |      |
| the mouse over, each |      |
|   button is showed.  |      |
|   (from outside to   |      |
|     inside of the    |      |
|       viewport)      |      |
|                      |      |
+-----------+----------+      |
            |                 |
+-----------v----------+      |
| When the user remove |      |
|  the mouse from the  |      |
| viewport the buttons |      |
|  go from inside to   |      |
|      outside in      |      |
|      hidden mode     |      |
+-----------+----------+      |
            |                 |
            +-----------------+

``` 

## Functional specification

#### Initial state
It only shows the viewport.

#### Transitions on
When the user pass the mouse over the container (that wrap the buttons and the viewport) appears (with transitions styles) the side buttons from outside to inside of the viewport.

#### Transitions off
When the user removes the mouse from the container, the buttons make a transition style effect going from inside to outside of the viewport, to be hidden.


## Technical spec



#### Modules breakdown to discover the solution.

###### Elements
By wrapping the buttons in divs, we can control them easily hteir position.

```
<div><button></button><div>
```

Also we can wrap both buttons and slider in a container to then apply the transitions and hidden effect.

```
<div id="container">
   <div class="btnContainer"><button></button><div>
   <div><img id="slider"><div>
   <div class="btnContainer"><button></button><div>
</div>
```

###### The overlayer
With the position property as `relative` in all the in question we can make the overlayer effect, also by setting the `display` property as `flex` in the container buttons and the main container we can center the elements all the time.


```
.btnContainer {
    position: relative;
    justify-content: center;
    align-items: center;
    display: flex;
}
```

```
#container {
    position: relative;
    display: flex;
    overflow: hidden;
}
```

###### The selector to apply the hover effect
To apply the transition effect when the mouse is over the viewport, we can select the main container and apply a hover effect to his buttons sons. 

```
#container:hover > .btnContainer {
}
```

###### The transitions
by changing the position of each buttonContainer with an `transition-property` that also has the `transition-timing-function` as `ease` we can achieve the desired linear movement. Also we need to use the prefixes to be sure that this property will work in all browsers.

```
#container:hover > .btnContainer {
    left: -400px;
    transition: left .2s ease;
    -moz-transition: left .2s ease;
    -webkit-transition: left .2s ease;
    -o-transition: left .2s ease;
    -ms-transition: left .2s ease;
}
``` 
We can apply the `transition-duration` as we want.

###### The hidden effect
To hidde the buttons when the 


XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX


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


XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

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