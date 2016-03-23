Snap.SVG Animator leverages the Snap.SVG javascript library for accessing and drawing SVG content. You can leverage the entire Snap.SVG API found in their [docs](http://snapsvg.io/docs/) as well as the following API's which are specific to this plug in.

##SVGAnim
**SVGAnim(json, width, height, fps)**  
Initializes an animation.  
`var _anim = new SVGAnim(json, 550, 400, 24);`

**this**  
In the context of a framescript this refers to the current timeline's movieclip object. Children can be referenced by their instance name on this object.

**play()**  
Play the current movieclip.

**stop()**  
Stop the current movieclip.

**gotoAndPlay(frame)**  
Go to defined frame number or label and continue to play.

**gotoAndStop(frame)**  
Go to defined frame number or label and stop.

**linkage**  
`var mcTimeline = _anim.linkage.myMcLinkageName;` 

**mc**  
Reference to the root movieclip of the animation.  
`_anim.mc.addChild(child);`

**s**  
The Snap.svg surface. For leveraging Snap.svg API's.

**resourceManager**  
The resource manager. For access to assets.

##MovieClip
**MovieClip(timelineData, SnapSurface, resourceManager, name)**  
Class for movieclip.  
`var myMC = new _anim.MovieClip(tl, _anim.s, _anim.resourceManager, name);`

**addChild(child)**  
Adds a child to the movieclip.
