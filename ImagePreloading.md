# Introduction #
*core-preloader* utilizes a fast algorithm for preloading images in parallel, thus reducing the response time of an application. Instead of sequential loading, *core-preloader* loads an array of images in parallel.


# Preloading images #
Example of image preloading with *core-preloader*:
```JavaScript
new preloader(ev => alert('All ' + ev.images.length + ' images loaded in ' + ev.time + 'ms'),
	'../../../../explorer/1.jpg',
	'../../../../explorer/2.jpg',
	'../../../../explorer/3.jpg',
	'../../../../explorer/4.jpg',
	'../../../../explorer/5.jpg',
	'../../../../explorer/6.jpg',
	'../../../../explorer/7.jpg',
	'../../../../explorer/8.jpg',
	'../../../../explorer/9.jpg',
	'../../../../explorer/10.jpg',
	'../../../../explorer/11.jpg',
	'../../../../explorer/22.jpg',
	'../../../../explorer/13.jpg',
	'../../../../explorer/14.jpg'
);
```

In the example above *core-preloader* will preload images passed as arguments of the constructor of the `preloader` class and then will execute a callback function also passed as an argument once all images are preloaded successfully.

# Preload CSS Images #

One may need to preload CSS images. Core Framework finds images used in available CSS sheets and preloads them on demand. Example:
```JavaScript
new preloader(ev => alert('All ' + ev.images.length + ' CSS images loaded in ' + ev.time + 'ms')).preloadCssImages();
```

