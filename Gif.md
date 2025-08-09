# Gif

This is the main `giflib` class. Have name `giflib.gif`

## Properties

### `Frames: { gifFrame.GifFrame }`
List of frames.

### `Frame: number`
Current frame

### `Parent: GuiBase?`
Parent of gif. Frames use all size of this frame. You can change it while animation running.

### `AnimationRunning: boolean`
animation running now

### `LoopAnimation: boolean`
Gif will repeat while it is true

### `IsLoaded: boolean`
show that frames loaded or not. 

### `Mode: number`
Gif mode. See [`gif.Mode`](#modes)

## Events

### `Completed`
Fires when the animation completes. If the animation is looping, it fires every time it restarts.

### `Destroying` 

Fire on destroying gif

## Functions

### `new(frames: { [number]: gifFrame.GifFrame }?, parent: Frame?, loopAnimation: boolean?, ShowFirstFrameBeforeStart: boolean? mode: number?): Gif`

Gif constructor.

You must specificity parent(you can do it later) for gif animation can working.

`loopAnimation` - animation is looped

If `ShowFirstFrameBeforeStart` is true first frame will showing before `gif.StartAnimation` call.

`mode` is value from [`gif.Mode`](#modes) enum.

The `Parent` element is simply a frame that contains all the frames while they are being displayed.

### `StartAnimation(self: Gif, noWaitPreload: boolean?)`
start gif animation. If gif not been preloaded yet thins function will run [gif.Preload](#preloadself-gif-skip-number--boolean)(you can skip that if you set arg `noWaitPreload` to true). 

If animation not been reset it will resume animation.

### `StopAnimation(self: Gif)`
Stop/pause animation

### `ResetAnimation(self: Gif)`
Set animation to start position. Don't stopping animation

### `RestartAnimation(self: Gif)`
Restart Animation. Run animation from start position.

### `Preload(self: Gif, skip: number? | boolean?)`
Preload images. Waiting while images loading.

`skip` - `true` for skip waiting of `IsLoaded`, or max delay

You should always preload gif before start it, otherwise you can notice the passes of personnel and flickering

### `AnimationLoop(self: Gif)`
This function is called by [`gif:StartAnimation`](#startanimationself-gif-nowaitpreload-boolean). It only performs 1 animation cycle, while constantly checking whether the animation is currently running (i.e. it will be interrupted if [`self.AnimationRunning`](#animationrunning-boolean) becomes equal to false during execution).

Can be called manually to perform a single animation.

### `SetFrame(self: Gif, frame: number)`
Set current frame, that showing now

### `Next(self: Gif)`
Next frame. If you need manually control animation.

### `Hide(self: Gif)`
Hide gif (hide all gif frames)

### `SetBackgroundTransparency(self: Gif, newTransparency: number`
Set BackgroundTransparency of Images

### `SetBackgroundColor(self: Gif, newColor: Color3)`
Set Frames background color

### `SetTransparency(self: Gif, newTransparency: number)`
Set transparency of gif image

### `SetResampleMode(self: Gif resampleMode: Enum.ResamplerMode)`
Set frames resample mode

### `SetScaleType(self: GifStruct, scaleType: Enum.ScaleType)`
Set Frames scale type

### `AddFrame(self: GifStruct, frame: gifFrame.GifFrame)`
Add frame to gif.

PS: you still can add/remove frames to [gif.Frames](#frames--gifframegifframe-) table. If add frame manually you should run [gif.Preload](#preloadself-gif-skip-number--boolean)


### `Destroy(self: Gif)`
Destroy gif. Destroying table, events and frames. Fire Destroying event

## Modes

Is enum 
```lua
gif.Mode.<Value>
```

Gif will have those modes:
+ `Combine` (Personnel are superimposed on each other)
+ `Replace` (Personnel replace each other)

`Replace` is default mode.
