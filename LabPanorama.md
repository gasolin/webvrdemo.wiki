# Lab 3: create panorama image

You will learn:
* take panorama image with Cardboard Camera app
* a-curvedimage

## Prerequisite

* Android or iOS device
* Please make sure you understand [Lab 1](LabBase) before following this Lab.

[fork this project](https://github.com/gasolin/webvrdemo) to start. Click up right `fork` button on `https://github.com/gasolin/webvrdemo` github page, it will fork a clone to your own repository.

## Take panorama image with Cardboard Camera app

Search and download [Cardboard Camera app](https://play.google.com/store/apps/details?id=com.google.vr.cyclops) from Play Store or App Store.

![Imgur](http://i.imgur.com/8zSj5qYl.png)

## Show image with A-Frame

![Imgur](http://i.imgur.com/qHO5T6Fl.png)

![Imgur](http://i.imgur.com/QbU8YGZl.png)


You can copy and paste

```
<a-scene>
  <a-curvedimage src="2016-05-23-14.51.12.jpg"
    height="140" radius="100" theta-length="360"
    rotation="0 0 0"></a-curvedimage>
  <a-sky color="darkgrey"></a-sky>
</a-scene>
```

In the body section, or refer to [cardboardcam.html](https://github.com/gasolin/webvrdemo/blob/gh-pages/cardboardcam.html) where you forked.

## Your Task

1. Replace your image in the `src` attribute of the `a-curvedimage` tag, then reload the page to see how it looks like.

2. Reference the [previous Lab](Lab360Image), use `a-assets` and #id to define the image resource in `a-asset` tag.
