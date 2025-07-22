# Guide how use giflib

Better if you lock at code. It have some comments, and you will understand what it doing. 

This library must running on client.

## Gif structure

### `Frames: { gifFrame.GifFrame }`
List of frames.

### `Frame: number`
Current frame

### `Parent`
parent of gif. Frames use all size of this frame. You can change it while animation running.

### `AnimationRunning: boolean`
animation running now

### `LoopAnimation: boolean`
gif will repeat where it ended

### `IsLoaded: boolean`
show that frames loaded or not

### `Mode: number`
Gif mode. See [`gif.Mode`](#modes)

## Functions

### Gif functions

#### `new(frames: { [number]: gifFrame.GifFrame }?,
	parent: Frame?,
	loopAnimation: boolean?,
	ShowFirstFrameBeforeStart: boolean?,
	mode: number?): Gif`

gif constructor.

you must specificity parent(you can do it later) for gif animation can working.

loopAnimation - animation is looped

If ShowFirstFrameBeforeStart is true first frame will showing before `gif.StartAnimation` call.

mode is value from [`gif.Mode`](#modes)

Parent is 

#### `StartAnimation(self: Gif, noWaitPreload: boolean?)`
start gif animation. If gif not been preloaded yet thins function will run `gif.Preload`(you can skip that if you set arg noWaitPreload to true). 

If animation not been reset it will resume animation.

#### `StopAnimation(self: Gif)`
Stop/pause animation

#### `ResetAnimation(self: Gif)`
Reset animation.

#### `RestartAnimation(self: Gif)`
Restart Animation. Reset and start animation.

#### `Preload(self: Gif)`
Preload images. Waiting while images not loading.

You should always preload gif before start it, otherwise you can notice the passes of personnel and flickering

#### `SetFrame(self: Gif, frame: number)`
Set current frame, that showing now

#### `Next(self: Gif)`
Next frame

#### `Hide(self: Gif)`
Hide gif (hide all gif frames)

#### `SetBackgroundTeasparency(self: Gif, newTransparency: number`
Set BackgroundTransparency of Images

#### `SetBackgroundColor(self: Gif, newColor: Color3)`
Set Frames background color

#### `SetTransparency(self: Gif, newTransparency: number)`
Set trancparency of gif image

#### `SetResampleMode(self: Gif resampleMode: Enum.ResamplerMode)`
Set frames resample mode

#### `SetScaleType(self: GifStruct, scaleType: Enum.ScaleType)`
Set Frames scale type

#### `AddFrame(self: GifStruct, frame: gifFrame.GifFrame)`
Add frame to gif.

PS: you still can add/remove frames to `gif.Frames` table. If add frame manually you should run `gif.Preload`

#### `Destroy(self: Gif)`
Destroy gif. Destroying table, events and frames. Fire Destroying event

### Frame functions

Gif frame struct not contain this methods, but  you can call them as `giflib.Frame.<method>(Frame, ...)`. Why? I think it's waste of memory.

#### `new(id: string, t: number): GifFrame`
Frame constructor

#### `Show(self: GifFrame, parent: Frame)` - Show frame. `parent` is Gif.ImageLabel

#### `WaitLoading(self: GifFrame)`

Wait while frame is loading

#### `Hide(self: GifFrame)`
Hide gif frame

#### `Destroy(self: GifFrame)`
Destroy gif frame

## Events

`Completed` - Fire on animation is ended. If animation is looped fires on every restarting

`Destroying` - Fire on destroying gif

## Modes

Is enum 
```lua
gif.Mode.<Value>
```

Gif will have those modes:
+ `Combine` (Personnel are superimposed on each other)
+ `Replace` (Personnel replace each other)

## Example

```luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local giflib = require(ReplicatedStorage.Pacakges.giflib)

local imageLabel = Instance.new("ImageLabel")

imageLabel.Parent = Players.LocalPlayer.PlayerGui:WaitForChild("ScreenGui")
imageLabel.Size = UDim2.fromScale(1, 1)

local mygif = giflib.Gif.new(
	{
		giflib.Frame.new("85510906103514", 0.08),
		giflib.Frame.new("108084812514916", 0.08),
		giflib.Frame.new("110413056991989", 0.08),
		giflib.Frame.new("138519472508007", 0.08),
		giflib.Frame.new("76126708840626", 0.08),
		giflib.Frame.new("105799496264978", 0.08),
		giflib.Frame.new("126677371037972", 0.08),
		giflib.Frame.new("110695448399045", 0.08),
		giflib.Frame.new("88405074787964", 0.08),
		giflib.Frame.new("82234753210135", 0.08),
		giflib.Frame.new("126380322008457", 0.08),
		giflib.Frame.new("73999504428848", 1)
	},
	imageLabel,
	true
)

mygif:StartAnimation()



wait(10)
mygif:StopAnimation()

wait(10)
mygif:StartAnimation() -- continue 



wait(10)

mygif:Destroy()

```
