# Carouhell reference

List of all features of all the extensions.

## Data attributes
<table>
 <tr><th>Attribute<th>Extension<th>Type<th>Description
 <tr><td>data-stay<td>-<td>int<td>Time (in ms) for the frame to stay before rolling to next one. Default 4000.
 <tr><td>data-load<td>-<td>JS<td>Code to execute when all extensions are loaded for this element; `this` points to the ul element.
 <tr><td>data-paused<td>-<td>bool<td>Falsy: autoplay (default). Anything else: start stopped.
 <tr><td>data&#8209;hover&#8209;pause<td>-<td>bool<td>Falsy: nothing (default). Anything else: pause rotation on mouseover event.
 <tr><td>data-dir<td>buttons<td>int<td>Positive number: rotate images left to right. Anything else: right to left (default). To change the direction, pause, then play needs to be called.
 <tr><td>data-left<td>buttons<td>ID<td>Element shifting frame to left if clicked. It also pauses rotation.
 <tr><td>data-right<td>buttons<td>ID<td>Element shifting frame to right if clicked. It also pauses rotation.
 <tr><td>data-play<td>buttons<td>ID<td>Element starting or resuming rotation if clicked.
 <tr><td>data-pause<td>buttons<td>ID<td>Element pausing rotation if clicked.
 <tr><td>data-stripe<td>stripe<td>ID<td>Element where an empty b element for each li item is generated (the active one has <i>active</i> class set)
</table>

## DOM element attributes
<table>
 <tr><th>Attribute<th>Extension<th>Type<th>Description
 <tr><td>t<td>-<td>int<td>Timer used for setInterval to rotate the frames.
 <tr><td>left<td>-<td>fn()<td>Shifts frame to left.
 <tr><td>right<td>buttons<td>fn()<td>Shifts frame to right.
 <tr><td>play<td>buttons<td>fn(int&nbsp;S)<td>Start/resume rotation autoplay. The image will stay for S milliseconds<br>if S is falsy, take data-pause attribute value or 4000 if is falsy, too.
 <tr><td>pause<td>buttons<td>fn()<td>Pause rotation
 <tr><td>stripeGenerator<td>stripe<td>fn(Element&nbsp;li)<td>If provided, this handler is called when filling the data stripe. It should return a newly created element instead of the default empty b. The li parameter is the corresponding li element in the carouhell.
 <tr><td>stripeShifted<td>stripe<td>fn(Element&nbsp;li,&nbsp;int&nbsp;i)<td>If provided, this handler is called anytime the active frame changes. The li parameter is the active frame and the i is its index in the stripe.
 <tr><td>shiftTo<td>stripe<td>fn(int&nbsp;i)<td>Shift frame (and the stripe) to show a frame with index i.
 <tr><td>effectStart<td>events<td>fn(bool&nbsp;left)<td>Defines the start of transition effect, where left is true iff the rotation is leftwards. The first li is the one that is going to go away. The default behaviour is rotation, just like without this extension. The li that is going to appear can be referenced as left? this.children[1] : this.lastElementChild.
 <tr><td>effectEnd<td>events<td>fn(bool&nbsp;left)<td>Analogous to effectStart(), this one defines the end of transition efect. By the time of its call, the first li is the one that replaced the li that went away. The old one can be referenced as left? this.lastElementChild : this.children[1].
 <tr><td>onPause<td>events<td>fn()<td>fires before the animation is paused
 <tr><td>onPlayed<td>events<td>fn()<td>fires before the animation is played
</table>

## Global functions

<table>
 <tr><th>Syntax<th>Extension<th>Description
 <tr><td>carouhell(Element&nbsp;ul)<td>-<td>Called once per carouhel ul element as soon as it appears in the DOM
 <tr><td>carouhell.mediaCSS(Element&nbsp;ul,&nbsp;int&nbsp;o)<td>mediaCSS<td>Called when condition in @media in CSS applies for every carouhell ul element. The o is the opacity of hidden element provided by the code sample below
</table>

To write your own extension, this pattern is recommended

```
carouhell = (f => u => { f(u)
  // u is the parent ul container here
})(carouhell);
```

To bind the custom opacity in @media CSS, this pattern is recommended

```
/* feeds 0.9 to the o parameter in carouhell.mediaCSS when max-width is 900px */
@media (max-width: 900px) {
  .carouhell+.css { opacity: 0.9 }
}
```