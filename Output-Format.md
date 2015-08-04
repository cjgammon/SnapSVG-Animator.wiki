### Current output:

**HTML Shell** `[document name].html` This is just a basic HTML file loading the scripts necessary for previewing.

**The Runtime** `SnapSVGAnimator/js/*` The Snap.svg javascript runtime, using requireJS modules. There is also potential minified output generated from Publish Settings.

**Timeline Data** `[document name].json` The timeline data representing the .fla, currently in JSON, may compress this more and potentially use other format to reduce file size.

The advantage of doing it like this is it allows us to potentially re-use the runtime for multiple animations. Re-using the 'Component' object, but passing the reference to the Timeline Data. The disadvantage is that the Timeline Data is separate from the Runtime requiring potentially multiple requests, (although if we refactor it to pass the Timeline Data as an object which is included in some earlier file then this may not be an issue).
