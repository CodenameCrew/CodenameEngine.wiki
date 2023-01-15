Events called through functions, should be simple? i think idk man i'm not even close to done lmaoo

# Cancellable Events

| Events | Arguments | Type | Descriptions |
| ---| --- | --- | --- |
| [CamMoveEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/CamMoveEvent.hx) | position | FlxPoint | Final camera position. |
| | bfCamPos | FlxPoint | Boyfriend's camera position. |
| | dadCamPos | FlxPoint | Dad's camera position. |
| | ratio | float | Ratio for lerping between Dad and BF. (0 = Focused on dad, 0.5 = Half way, 1 = Focused on BF |
| | focusBF | bool | Whenever the camera focuses BF more than dad. |
| ---| --- | --- | --- |
| onCountdown(event:CountdownEvent) | event.cancel() | Cancels the event. |
| | event.spritepath | Path of Countdown Sprite. |

https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/CamMoveEvent.hx


# Not Cancellable Events
