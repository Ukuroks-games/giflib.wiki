# Guide how use giflib

Better if you lock at code. It have some comments, and you will understand what it doing. 

> This library must running only on client.

This have a two classes: [`Gif`](Gif) and  [`GifFrame`](GifFrame). Usually you need interact only with [`Gif`](Gif).


Creating default animation:
```luau
local a = giflib.gif.new(
    {
        giflib.gifFrame.new("id", delay)
    },
    AnimationFrame
)
```

