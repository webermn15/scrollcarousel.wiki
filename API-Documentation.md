# ScrollCarousel is designed to work out of the box for simple & accessible horizontal carousel designs.
### How to use this plugin
Once you have imported the plugin into your project, just call the initialization method `weberCarousel()` on the ***parent element of the individual items of your carousel***. 

You may pass options via an object in the init method, like `weberCarousel({option: 'value'});` or as the `data-carousel` data attribute on the carousel parent element.

### Styling
Included in the repository is a minified CSS file with the minimum styles necessary for Scroll Carousel. 

> As of now you need to manually added the appropriate classes to your HTML elements, but soon it will dynamically add the appropriate classes once it is instantiated on the correct element. I also have plans to allow dynamic class naming of the generated arrows/indicators buttons so you can easily style the buttons to your liking.

# API Options
## snapOffset
*Type: Number*
*Default: 0*

snapOffset represents a number, in **pixels** that you would like to adjust the alignment of items by. In this example, a snapOffset of 15 shifts the snap 15px to the right:
```javascript
$('carousel-container').weberCarousel({offsetSnap: 15});
```
> ADD IMAGE REPRESENTATION

## snapAlignment
*Type: String* enums => ['left', 'right', 'center']
*Default: 'left'*

snapAlignment's value sets the child items snapping behavior. 'left' snaps children to the left edge of the carousel container, 'right' to the right, and 'center' centers the child element.