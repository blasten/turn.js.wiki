**Browse the turn.js API**

### Constructor<br />
　`$('selector').turn([options]);`<br><br>
　Creates an instance of turn. <br /><br />
　Example: `$('selector').turn({page:1});`<br>

**options**

* acceleration - Sets the hardware acceleration mode, default: true
* display (r3) - Defines the initial display, default:double
* duration - Sets the duration of the effect in microseconds, default: 600
* gradients - Sets the gradient mode, default: true
* height - Defines the height, default: `$('selector').height()`
* inclination (r3) - Defines the inclination of the folded page when turning, default: 0
* page - Defines the initial page, default: 1
* pages - Sets the number of pages, default: `$('selector').children().length`
* when (r3) - Defines the events (see the _Event_ section for more), default: empty object
* width - Defines the width, `$('selector').width()`
* corners - Defines which corners can be set as active, default: {backward: ['bl', 'tl'],forward: ['br', 'tr'],all: ['tl', 'bl', 'tr', 'br']}

##  Properties<br />
### display<br />
　Gets the current display. The possible values are `double` and `single`.<br /><br />
　`$('selector').turn('display');`

### page<br />
　Gets the current page.<br /><br />
　`$('selector').turn('page');`

### pages (r3)<br />
　Gets the number of pages.<br /><br />
　`$('selector').turn('pages');` 

### view<br />
　Gets the current view. A view is basically an array of two values, in which the key [0] is the left page and [1] the right page.<br />　 In cases where there is only one page, the value will be zero.<br /><br />
`$('selector').turn('view');`

## Methods<br />

### addPage (r3)<br />
　Adds a page using `element` as content. If `pageNumber` is not defined, the page will be added at the end<br /><br />
 `$('selector').turn('addPage', element[, pageNumber]);`

### animating<br />
　Detects if there is an animation.<br /><br />
　`$('selector').turn('animating');`

### display (r3)<br />
　Sets the display. The possible values are `double` and `single`.<br /><br />
　`$('selector').turn('display', displayMode);`

### disable<br />
　Disables and enables the effect.<br /><br />
　`$('selector').turn('disable', disableBool);`

### hasPage (r3)<br />
　Detects if a page is already in the book or magazine.<br /><br />
 `$('selector').turn('hasPage', pageNumber);`

### next<br />
　Turns to the next view.<br /><br />
　Example: `$('selector').turn('next');`

### page<br />
　Turns to a specific page. The page number must be a Number.<br /><br />
 `$('selector').turn('page', pageNumber);`

### pages (r3)<br />
　Sets the number of pages.<br /><br />
 `$('selector').turn('pages', numberOfPages);`

### previous<br />
　Turns to the previous view.<br /><br />
　Example: `$('selector').turn('previous');`

### range (r3)<br />
　Gets a range of pages from  `pageNumber ` needed to keep in memory.<br /><br />
 `$('selector').turn('range', pageNumber);`

### removePage (r3)<br />
　Removes a page<br /><br />
 `$('selector').turn('removePage', pageNumber);`

### resize<br />
　Resets the size of all the wrappers used by turn.<br /><br />
　 `$('selector').turn('resize');`

### size<br />
　Changes the size.<br /><br />
`$('selector').turn('size', width, height);`

### stop<br />
　Stops the current page flip effect.<br /><br />
　`$('selector').turn('stop');`

## Events<br />
Turn.js allows you to define events in two different ways:

1. You can use the reserved key `when` within your `options` for the initial configuration.

`$('#selector').turn({when: {turn: function(e, page, view){ alert('page'+page);  }}};`

2. Using the jQuery's method `bind` to add listeners.

`$('#selector').bind('turn', turnEvent);`

## List of events<br />

### end<br />
　This event was removed in the 3rd release.<br /><br />

### first (r3)<br />
　Fired when the page is set to 1.<br /><br />

### last (r3)<br />
　Fired when the page is set to $('#selector').turn('pages') <br /><br />

### start<br />
Fired before the folded page appears.<br /><br />
_Arguments_

1. event - Event object

2. page - Page object

3. corner - Corner selected. The corners can be: **tl** (top left), **tr** (top right), **br** (bottom right), **bl** (bottom left).

_Prevent default_

It's possible to prevent the default action, which is to show the folded page. In order to prevent it, use `event.preventDefault()`

### turning<br />
Fired before a page starts turning.<br /><br />
_Arguments_

1. event - Event object 

2. page - The new page number

3. view - The new view.

_Prevent default_

The default action is to turn the page. In order to prevent it, use `event.preventDefault()`

### turned<br />
Fired when a page has been turned.<br /><br />
_Arguments_

1. event - Event object 

2. page - The new page number

3. view - The new view.

## CSS SubClasses<br />

### .p[0-9]+<br />
　A subclass for specific pages.<br /><br />
　Example:<br />
　**Page 1** -> .p1 -> `$('selector .p1')`<br />
　**Page 2** -> .p2 -> `$('selector .p2')`<br />

### .turn-page<br />
　A common subclass for every page.<br /><br />

## Tips<br />

1. turn.js allows you to concatenate different methods, just like jQuery.

`$('selector').turn('next').turn('next');`

`$('selector').turn('next').turn('previous');`

`$('selector').turn('next').turn('stop');`