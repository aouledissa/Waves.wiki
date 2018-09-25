![](https://jitpack.io/v/andromedcodes/Waves.svg)
# [Waves](https://github.com/andromedcodes/Waves) - Yet A Better Shimmer Api (YABS)

Waves is simply a light weight library that adds shimmer effect for any view you assign to it.

# [Setup](https://github.com/andromedcodes/Waves/blob/andromedcodes-patch-readme/README.md)

# Usage

**1. Add views manually**

Once [Waves](https://github.com/andromedcodes/Waves) is setup, you can start to add views you want to have shimmer effect on. Use the provided Builder method `on(View view)` to tell [Waves](https://github.com/andromedcodes/Waves) which views to apply shimmer effect on. End the `RequestBuilder` with `start()` to start the shimmer effect.
``` java
Waves.on(sampleTitle) // sampleTitle view reference
     .on(findViewById(R.id.sampleImg)) // sampleImg view reference
     .start(); // start shimmer effect on the previous views
```

By default, Waves automatically applys a foreground layer on each view with a default gray color `#D3D3D3` and a moview shade with a default color `#E3E3E3`.

**2. Customize shimmer colors**
