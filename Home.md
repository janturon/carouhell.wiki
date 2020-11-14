# Carouhell reference

List of all features of all the extensions.

## Data attributes
<table>
 <tr><th>Attribute<th>Extension<th>Type<th>Description
 <tr><td>data&#8209;stay<td>-<td>int<td>Time (in ms) for the frame to stay before rolling to next one. Default 4000.
 <tr><td>data&#8209;load<td>-<td>JS<td>Code to execute when all extensions are loaded for this element; `this` points to the ul element.
 <tr><td>data&#8209;dir<td>buttons<td>int<td>Positive number: rotate images left to right. Anything else: right to left (default). To change the direction, pause, then play needs to be called.
 <tr><td>data&#8209;left<td>-, buttons<td>ID<td>Element shifting frame to left if clicked. It also pauses rotation.
 <tr><td>data&#8209;right<td>buttons<td>ID<td>Element shifting frame to right if clicked. It also pauses rotation.
 <tr><td>data&#8209;play<td>buttons<td>ID<td>Element starting or resuming rotation if clicked.
 <tr><td>data&#8209;pause<td>buttons<td>ID<td>Element pausing rotation if clicked.
 <tr><td>data&#8209;stripe<td>stripe<td>ID<td>Element where an empty b element for each li item is generated (the active one has <i>active</i> class set)
</table>

## DOM element attributes
<table>
 <tr><th>Attribute<th>Extension<th>Type<th>Description
 <tr><td>t<td>-<td>int<td>Timer used for setInterval to rotate the frames.
 <tr><td>left<td>-<td>fn()<td>Shifts frame to left.
 <tr><td>right<td>buttons<td>fn()<td>Shifts frame to right.
 <tr><td>play<td>buttons<td>fn(int&nbsp;S)<td>Start/resume rotation autoplay. The image will stay for S milliseconds<br>if S is falsy, take data-pause attribute value or 4000 if is falsy, too.
 <tr><td>pause<td>buttons<td>fn()<td>Pause rotation
 <tr><td>sItem<td>stripe<td>fn(Element&nbsp;li)<td>If provided, this handler is called when filling the data stripe. It should return a newly created element instead of the default empty b. The li parameter is the corresponding li element in the carouhell.
 <tr><td>shift<td>stripe<td>fn()<td>If provided, this handler is called anytime the active frame changes.
 <tr><td>shiftTo<td>stripe<td>fn(int&nbsp;i)<td>Shift frame (and the stripe) to show a frame with index i.
 <tr><td>in<td>effects<td>fn(int&nbsp;dir)<td>Defines the transition effect, where dir is -1 for left and +1 for right shift. The first li is the one that is going to go away. The default behaviour is rotation, just like without this extension. The li that is going to appear can be referenced as left? this.children[1] : this.lastElementChild.
 <tr><td>out<td>effects<td>fn(int&nbsp;dir)<td>Cleans styles after transition efect. If not provided, the default behaviour is to clean all inline styles of all direct children. By the time of its call, the first li is the one that replaced the li that went away. The old one can be referenced as left? this.lastElementChild : this.children[1].
 <tr><td>mediaCSS<td>effects<td>fn(int&nbsp;o)<td>Called when condition in @media in CSS applies for every carouhell ul element. The o is the opacity of hidden element provided by the code sample below
</table>

To write your own extension, this pattern is recommended

```
carouhell = (f => u => { f(u)
  // u is the parent ul container here
})(carouhell);
```

To bind the custom opacity in @media CSS, this pattern is recommended

```
/* feeds 9 (0.9 x 10) to the parameter in carouhell.mediaCSS when max-width is 900px */
@media (max-width: 900px) {
  .carouhell+.css { opacity: 0.9 }
}
```