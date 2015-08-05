### Current output:

**HTML**  
`[document name].html`  
This is just a basic HTML file loading the scripts necessary for previewing.

**Runtime**  
`SnapSVGAnimator/js/*`  
The Snap.svg javascript runtime, using requireJS modules. There is also potential minified output generated from Publish Settings.

**Timeline Data**  
`[document name].json`  
The timeline data representing the .fla, currently in JSON, may compress this more and potentially use other format to reduce file size.

The advantage of doing it like this is it allows us to potentially re-use the runtime for multiple animations. Re-using the 'Component' object, but passing the reference to the Timeline Data. The disadvantage is that the Timeline Data is separate from the Runtime requiring potentially multiple requests, (although if we refactor it to pass the Timeline Data as an object which is included in some earlier file then this may not be an issue).

### Thoughts on improving output:
Maybe have option to include Timeline Data inside of The Runtime js output as a variable? 

The Component object could be exposed globally so we could instantiate it outside of require modules.

JSON loaded and Component instantiated inside HTML to show example of how to edit and use outside of Require.

At some point do we want to break dependence from Snap.svg and/or requirejs?

**remove requirejs dependency, make simpler concatenation build system and make extendable plugin like system for rendering surfaces to easily swap out svg libraries or other**