Welcome to the hoplon/ui FAQ!

### How can we use it?
As of writing, hoplon/ui isn't available yet in clojar. But, of course, and can use it and, in fact, it would be great if you gave it a try!  While we continue to uncover occasional cases we didn’t account for, this is the fastest we’ve ever built a client side application.

If you checkout `https://github.com/hoplon/hoplon/tree/responsive-layout-attributes` and `build-jar`, then clone `hoplon/ui` and `boot build` or `boot hoplon -m build-jar`, you should be able to start using it.

### Where are you at?
The biggest deficiencies right now are:
1. the responsive layout logic leaks due to the fact we haven’t written the logic to detach the handlers, 
2. the responsive layouts initialize to the largest screen size, 
3. the box model hasn’t been applied to the body element within the window element itself, so there has to be another elem within it to use certain attributes,
4. the component libraries themselves need to be built out.

[7:41] 
wrt #4, my next steps are to properly implement checkboxes and dropdowns

[7:43] 
help building out the individual component elements would also be much appreciated; i think the process is relatively straightforward at this point by emulating existing elements such as `button` or `image`.

### What attributes can `window` element take?
You can find those here: https://github.com/hoplon/ui/blob/master/src/hoplon/ui.cljs.hl#L551