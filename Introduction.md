## The summary
[Heaps](https://heaps.io) is a great tool that offers a lot of control over what you can do with it. Its barebone features are probably the main reasons people are sticking with it. It is [open source](LINK) so you can add any feature/bugfix you want yourself by directly digging into the code. The downside is that it requires you to implement all your most relevant high-level features yourself, which is a daunting task to not so experienced developers.

That's how NBase was made. NBase is a library that I built on top of heaps which provides classes that will make my indie game dev journey easier. It only provides classes for the 2D side of Heaps for now, but 3D is planned.

It is currently in its early stage and in very active development, but you already get some cool features on top of Heaps' features. As of v0.1.2 :
 - An atlas class for combining your images into one single texture.
 - A sprite class for displaying your images and "complex" resources like aseprite files, gifs and spritesheets.
 - Scene/subscene/interactive classes for allowing you to have more complex interactions, having scene on scene on scene, etc...
 - An "all-in-one" file system that provides you with hot-reloading on javascript target with a local server, and boost your game loading times using multithreading.
 - A Tween class.
 - A Graphics class for drawing using less lines of code and complex fill operations.
 - Object classes have tags
 - A manager class, which can be used for creating/switching scenes.
 - A camera class with some nice functions for dealing with objects added to the camera and rescaling of objects. (Its the "scroller" kind.)
 - Etc...

Also, at least 90% of the code is documented so that you can understand, learn and build your own stuff from it if you want.

CC0 license, so you can just do whatever the hell you want with the code, no mention required.

## Alternatives
NBase isn't the only one of its kind, you can also check out [Deepnight's gameBase](https://github.com/deepnight/gameBase). (The creator and former lead of Dead Cells.)

Compared to NBase, it is more mature and has been here for some time. The reason that I didn't go with it though was that the learning curve (a long time ago) was still a bit too high for me, but also - mostly - because I just like making things precisely my own way and not worry about the reliability of the code.

Don't think too much about which to choose. Get a feel by trying them both, and go with whatever makes you the most comfortable.

If you have a question or need some help, check out the relevant links below.