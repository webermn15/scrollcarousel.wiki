# ScrollCarousel is designed to work out of the box for simple & accessible horizontal carousel designs.
### How to use this plugin
Once you have imported the plugin into your project, just call the initialization method `weberCarousel()` on the ***parent element of the individual items of your carousel***. 

You may pass options via an object in the init method, like `weberCarousel({option: 'value'});` or as the `data-carousel` data attribute on the carousel parent element.

### Styling
Included in the repository is a minified CSS file with the minimum styles necessary for Scroll Carousel. 

> As of now you need to manually added the appropriate classes to your HTML elements, but soon it will dynamically add the appropriate classes once it is instantiated on the correct element. I also have plans to allow dynamic class naming of the generated arrows/indicators buttons so you can easily style the buttons to your liking.

# API Options
## snapOffset
*Type: Number* | *Default: 0*

snapOffset represents a number, in **pixels** that you would like to adjust the alignment of items by. In this example, a snapOffset of 15 shifts the snap 15px to the right:
```javascript
$('carousel-container').weberCarousel({offsetSnap: 15});
```
> ADD IMAGE REPRESENTATION

## snapAlignment
*Type: String - enums => ['left', 'right', 'center']* | *Default: 'left'*

snapAlignment's value sets the child items snapping behavior. 'left' snaps children to the left edge of the carousel container, 'right' to the right, and 'center' centers the child element.

## snapLeeway (WIP)
*Type: Number* | *Default: 5*

When the carousel is scrolled manually, snapLeeway dictates the margin of difference **in pixels** needed for an alignment to occur. If an element's boundary falls within snapLeeway's value from where it is supposed to align, Scroll Carousel does not attempt to align it further.

## preventEdgeSnapping
*Type: Boolean* | *Default: true*

preventEdgeSnapping disables snap alignment at the very end or beginning of a carousel. This is useful because at some widths, the first and last items of the carousel become obscured after alignment occurs.

## buttonType
*Type: String - enums => ['arrows', 'indicators']* | *Default: 'arrows'*

Scroll Carousel generates navigation buttons to assist viewing it's contents. By default, 'arrows' creates 'Prev' and 'Next' buttons that progress or regress through the contents. 'indicators' creates a button for each item of the carousel that represents which item is currently focused and allows you to jump directly to specific items.
> ADD EXAMPLE AND IMAGE REPRESENTATION

## fadeObscured (WIP)
*Type: Boolean* | *Default: false*

fadeObscured generates a slightly opaque overlay on top of items that are partially in view but not focused.

## fadeOpacity (WIP)
*Type: Number - range => [0, 0.1, 0.2... 1]* | *Default: 0.5*

This option allows you to set the opacity of the overlay created by fadeObscured, if you have it enabled.

## animationLength
*Type: Number - milliseconds* | *Default: 250*

animationLength sets the snap animation timing using milliseconds. The default, 250ms, is equivalent to 0.25 seconds.

## debounce
*Type: Number - milliseconds* | *Default: 200*

Scroll Carousel's snap alignment is by default debounced to ensure a smooth user experience. The debounce option allows you to adjust how long of a delay you'd like before the debounced alignment function is called.