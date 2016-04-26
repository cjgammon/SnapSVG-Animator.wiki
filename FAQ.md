# Frequently Asked Questions

**How do I append the SVG Element for an exported animation to a specific DOM node?**  
This can be achieved by accessing the node of the Snap.svg surface, through the `s` attribute of the SVGAnim object.
```
comp = new SVGAnim(json, width,height,fps);  
container.appendChild(comp.s.node); 
```