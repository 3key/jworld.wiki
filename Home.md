JWorld  makes it easy to create camera animations in the browser without any plugins. 
It is a fast and lightweight 3D-sprite engine based on HTML5 and CSS-3D transforms. 
Set camera position and rotation, move and rotate about local axis, and set the field of view. 
Html elements can be positioned, rotated, and scaled in 3d

Demo: [3key.github.io/jworld/](http://3key.github.io/jworld/)


Modes for world function

* add                | Add a div to the view
* addElements        | Add Array of sprite divs, the children of a div, or a jquery object to a view
* animation          | Set css keyframe animations
* browserPrefix      | Prefix for Javascript
* clearAll           | Clears all items in internal memory from all views 
* container          | Returns the html element for views and sprites
* css                | Set special css properties with correct browser prefix like perspective, transform, transition etc.
* cssPrefix          | Prefix for css
* frameRate          | frameRate for internal rendering update, default: 50 fps. The frameRate does not change the frameRate for css-transitions and animations
* get                | Get value
* matrixChannel      | Create a new keyframe channel for css animation, arguments: channel-name, optional-object3d, frame1, ... frameN
* matrixTransition   | Set css transition property for css transform
* object3d           | Returns the core Object3d object for views and sprites
* remove             | Remove a div from view
* removeElements     | Remove a list of sprite divs from the view
* reset              | Reset the transform of the item
* set                | Set value
* support            | Boolean indicates if css 3d transform is available
* update             | Redraw the item or view
* updateSize         | Update the view size

Property Table for world function (get/set)

* Num **x**               | Object Position X
* Num **y**               | Object Position Y
* Num **z**               | Object Position Z
* Func **moveX**           | Move Object on local X axis
* Func **moveY**           | Move Object on local Y axis
* Func **moveZ**           | Move Object on local Z axis
* Func **offsetX**         | Move Object by X offset
* Func **offsetY**         | Move Object by Y offset
* Func **offsetZ**         | Move Object by Z offset
* Func **rotateX**         | Object Rotation X
* Func **rotateY**         | Object Rotation Y
* Func **rotateZ**         | Object Rotation Z
* Func **offsetRotateX**   | Rotate Object by X offset
* Func **offsetRotateY**   | Rotate Object by Y offset
* Func **offsetRotateZ**   | Rotate Object by Z offset
* Func **localRotateX**    | Rotate Object on local X axis
* Func **localRotateY**    | Rotate Object on local Y axis
* Func **localRotateZ**    | Rotate Object on local Z axis
* Num  **scaleX**          | Object Scale X
* Num  **scaleY**          | Object Scale Y
* Num  **scaleZ**          | Object Scale Z
* Dyna **pivotX**          | Registration point for sprites, string, left, center, right or number
* Dyna **pivotY**          | Registration point for sprites, string, top, middle, center, bottom or number
* Dyna **pivotZ**          | Registration point for sprites, string, center or number
* Num  **width**           | Camera width
* Num  **height**          | Camera height
* Num  **fov**             | Camera field of view in degree
* Num  **perspective**     | Camera perspective
* Bool **noSetup**         | dont create 3d sprites when the view is created, default is false
* Bool **clearCss**        | clear css3d style sheets

Examples for jworld.js
 
`<div class="camera" data-fov="45" data-z="-100">`

`   <div class="sprite sprite-1" data-x="-200" data-rotate-y="-25">A Sprite</div>`

`   <div class="sprite sprite-2" data-x="200" data-rotate-y="25">A Sprite</div>`

`</div>`

 
// create camera(s) and also setup child nodes in the view as 3d sprites

`var cams = $(".camera").world();`
 

// or with setup variables

`var cams = $(".camera").world( {width:320, height:240, fov:70, x:0,y:0,z:-250, rotateX:25} );`

 

// change camera/view properties

`$(".camera").world( { width:1920, height:1080, fov:57, z:-750, rotateX:12.5 } );`

 
// add one sprite to a view

`cams.world ( "add", $(".sprite") );`
 

// add a list of sprites to a view

`cams.world ( "addElements", $(".sprite") );`

 

// remove a list of sprites from a view

`cams.world ( "removeElements", $(".sprite") );`

 

// get transform 

`var position = $(".sprite1").world( "get", {x:0,y:0,z:0} );`
 

// transform sprites

`$(".sprite1").world( "set", {x:0,y:0,z:0, rotateX:0,rotateY:0,rotateZ:0, scaleX:1,scaleY:1,scaleZ:1 } );`

 
		
// modify transform of sprites or the view:

`$(elements).world( "set", {x:0,y:0,z:0, rotateX:0,rotateY:0,rotateZ:0, scaleX:1,scaleY:1,scaleZ:1} );`	
  
`$(elements).world( "x", val); // set x position on all elements`

`$(elements).world( "rotateX", val); // set x rotation in degree on all elements`

`$(elements).world( "scaleX", val); // set x scale on all elements (0-1)`

 
	
// get properties of first element:

`value = $(elements).world( "x" ); // get x position of first Element`

`value = $(elements).world( "rotateX" ); // get x rotation in degree of first Element`

`value = $(elements).world( "scaleZ" ); // get z scale of first Element (0-1)`

`properties = $(elements).world( "get", {x:0,y:0,z:0, rotateX:0,rotateY:0,rotateZ:0, scaleX:0,scaleY:0,scaleZ:0} ) `
 

// set properties:

`$(elements).world( "move", {x:0,y:0,z:1}, 25 ); // move on axis`

`$(elements).world( "moveX", 3 ); // move on local x axis`

`$(elements).world( "moveY", 5 ); // move on local y axis`

`$(elements).world( "moveZ", 7 ); // move on local z axis`

`$(elements).world( "rotate", {x:0,y:1,z:0}, 90 );  // rotate on axis`

`$(elements).world( "localRotateX", 90 ); // rotate on local x axis`

`$(elements).world( "localRotateY", 30 ); // rotate on local y axis`

`$(elements).world( "localRotateZ", 45 ); // rotate on local z axis`
	
 

// special methods

`$(elements).world("update"); // Redraw`

`$(elements).world("updateSize"); // Update after size changed`

`$(elements).world("reset"); // Reset transform`

`$(elements).world("doubleSided", false); // hide backfacing sprites`

`$(elements).world("matrixTransition", "1s ease-in"); // set css transitions`

`$(elements).world("css", "transition", "opacity 2s ease-in"); // set css property with prefixed name`


Supported Browser's

* Safari 4+
* Chrome 12+
* Mozilla 10+
* IE 10+ 
* ios 3.2+
* opera 15+
* see http://caniuse.com/transforms3d

Known Problems

* Dont use matrixTransition, instead animate every property "by hand" in a frame handler loop.
  Animation with matrixTransition uses css transitions for animation wich is different in Webkit Mozilla and IE. 
  In Mozilla matrixTransition on views looks strange but on sprites it should be fine. 
  In IE-10 matrixTransition have no effect on views and looks strange on sprites .
  At least the end frame is the same in all browsers
* Problems with z-sorting in IE-10. 
  In IE sorting is done by jworld with the center of the sprite wich is not very accurate	
* Problems with near clipping/culling of large sprites in Mozilla
* Since IE don't support full css3d transforms, rendering in IE-10 is very slow compared to Webkit/Mozilla