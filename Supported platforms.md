From Heaps' Github:
> Heaps is currently working on:
>  - HTML5 (requires WebGL)
>  - Mobile (iOS, tvOS and Android)
>  - Desktop with OpenGL (Win/Linux/OSX) or DirectX (Windows only)
>  - Consoles (Nintendo Switch, Sony PS4, XBox One - requires being a registered developer)
>  - Flash Stage3D

So when using NBase you can still compile and run your games for these platforms.

But...
1) NBase's filesystem hasn't been tested on other platforms so you might want to disable it and use another one if it doesn't work. ([See file systems.](https://heaps.io/documentation/resource-management.html))

2) Making a Heaps application on mobile is not so straightforward unfortunately. Here are some resources that helps: [zyheaps](https://github.com/rainyt/zyheaps) - [altef's repo](https://github.com/altef/heaps-android)