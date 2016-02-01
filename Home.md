slimScroller.js
A slim smooth-scrolling script under 350 bytes (gzipped), with no other dependencies (No jQuery).

Two versions

SlimScroller Base

339 bytes gzipped564 bytes uncompressed
The base version includes support for one type of scroll-target:

CSS selector ( eg.slimScroller.scroll("p:first-of-type"))
SlimScroller Full

565  bytes gzipped1010 bytes uncompressed
The full version includes support for four types of scroll-targets:

Position in pixels ( eg.slimScroller.scroll(200))
CSS selector ( eg.slimScroller.scroll("p:first-of-type"))
Direct JavaScript HTML-element ( eg.slimScroller.scroll(document.querySelector(p#hi)))
Hashtags

By executingslimScroller.bind()when the dom finishes loading, SlimScroller will also animate same-page hashtag-scrolling in anchor tags.

How to scroll

Just use theslimScroller.scroll-function with the following parameters.

RequiredScroll-target according to SlimScroller-version
OptionalDuration inms
OptionalSwitch to horizontal-scrolling inboolean
OptionalCallback-function with resulting scroll-position as parameter
Demo

Yes. It is hostedhere.

NPM

Yes. Usenpm install slimscroller.

Thanks

This is a smaller fork ofalicelieutier's smoothScroll.