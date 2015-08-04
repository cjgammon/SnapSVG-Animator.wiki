Currently the output consists of:

**HTML Shell** `[document name].html` This is just a bare HTML file for previewing output.

**The Runtime** `SnapSVGAnimator/js/*` The Snap.svg javascript runtime.

**Timeline Data** `[document name].json` The timeline data representing the .fla.

The advantage of doing it like this is it allows us to potentially re-use the runtime for multiple animations. Re-using the 'Component' object.
