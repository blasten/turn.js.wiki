## Constructor<br />
　$('selector').turn([options]);<br /><br />
　Creates an instance of turn.<br /><br />
　Example: $('selector').turn({page:1});<br /><br />
　Parameters:<br />
### options<br />
<p>
　* width (type: number, default: $('selector').width())<br /><br />
　* height (type: number, default: $('selector').height())<br /><br />
　* page (type: number, default: 1)<br /><br />
　* gradients (type: boolean, default: true)<br /><br />
　* duration (type: number, default: 600)<br /><br />
　* acceleration (type: boolean, default: true)<br /><br />
</p>
### Calling methods or properties<br />
　$('selector').turn(property | method [, parameters]);<br /><br />
##  Properties<br />
### page<br />
　Gets the current page.<br /><br />
　Example: alert($('selector').turn('page'));<br />
### view<br />
　Gets the current view. A view is basically an array of two values, in which the key [0] is the left page and [1] the right page.<br />　 In cases where there is only one page, the value will be zero.<br /><br />
　Example: alert($('selector').turn('view'));<br /><br />
## Methods<br />
### page<br />
　Turns to a specific page. The page number must be a Number<br /><br />
　Example: $('selector').turn('page', 2);<br />
### next<br />
　Turns to the next view.<br /><br />
　Example: $('selector').turn('next');<br />
### previous<br />
　Turns to the previous view.<br /><br />
　Example: $('selector').turn('previous');<br />
### stop<br />
　Stops the current page flip effect.<br /><br />
　Example: $('selector').turn('next').turn('stop');<br />
### resize<br />
　Resets the size of all the wrappers used by turn.<br /><br />
　Example: $('selector').turn('resize');<br />
### disable<br />
　Disables and enables the effect.<br /><br />
　Example: $('selector').turn('disable', true);<br /><br />
### size<br />
　Changes the size of the publication.<br /><br />
　Example: $('selector').turn('size', 1000, 500);<br /><br />
## Events<br />
### turning<br />
　Fired before a page starts turning.<br /><br />
　Example:$('selector').bind('turning', function(e, page) { console.log(page+' says bye...'); });<br />
### turned<br />
　Fired when a page has been turned.<br /><br />
　Example:$('selector').bind('turned', function(e, page, pageObj) { alert('Page turned to '+page); });<br />
### start<br />
　Fired before the folded page is showed.<br /><br />
　Example:$('selector').bind('start', function(e, turn) { console.log('Is it turning?' + turn); });<br />
### end<br />
　Fired after the folded page is hidden.<br /><br />
　Example: $('selector').bind('end', function(e) { });<br /><br />
## CSS SubClasses<br />
### .p[0-9]+<br />
　You can use this subclass in order to add CSS attributes in a specific page.<br /><br />
　Example:<br />
　Page 1 -> .p1<br />
　Page 2 -> .p2<br />
### .turn-page<br />
　You must use this subclass to define the size of all the pages.<br /><br />
## Examples<br />
　$('selector').turn('next').turn('next');<br />
　Passes two views from the current one.<br />
　$('selector').turn('next').turn('previous');<br /><br />
　Nothing happens.<br />
　$('selector').turn('next').turn('stop');<br />
　Passes the current view to the next one without page flip effect.<br />