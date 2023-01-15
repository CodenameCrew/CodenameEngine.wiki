Events called through functions, should be simple? i think idk man i'm not even close to done lmaoo

NOTE: all events can be cancelled by using `event.cancel();` EXCEPT for when you are using `function onGetCamPos()`.

# [CamMoveEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/CamMoveEvent.hx)

| Events | Argument | Type | Description |
| ---| --- | --- | --- |
| [CamMoveEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/CamMoveEvent.hx) | position | FlxPoint | Final camera position. |
| | bfCamPos | FlxPoint | Boyfriend's camera position. |
| | dadCamPos | FlxPoint | Dad's camera position. |
| | ratio | float | Ratio for lerping between Dad and BF. (0 = Focused on dad, 0.5 = Half way, 1 = Focused on BF |
| | focusBF | bool | Whenever the camera focuses BF more than dad. |
| ---| --- | --- | --- |
| [CountdownEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/CountdownEvent.hx) | swagCounter | int | At which count the countdown is. Normally goes 0-1-2-3-4 unless `PlayState.instance.introLength` is changed. |
| | volume | float | Volume at which the intro countdown sound will play. |
| | soundPath | string | Path of the intro sound that'll be played. |
| | spritePath | string | Path to the sprite path that'll be shown. |
| | scale | float | Scale of the sprite. |
| | antialiasing | bool | Whenever antialiasing is enabled or not. |
| | sprite | FlxSprite | Created sprite, only available in `onPostCountdown`. |
| | spriteTween | FlxTween | Created tween for the sprite, only available in `onPostCountdown`. |
| | sound | FlxSound | Created sound, only available in `onPostCountdown`. |
| ---| --- | --- | --- |
| [DanceEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/DanceEvent.hx) | | | |
| ---| --- | --- | --- |
| [DirectionAnimEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/DirectionAnimEvent.hx) | | | |
| ---| --- | --- | --- |
| [InputSystemEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/InputSystemEvent.hx) | | | |
| ---| --- | --- | --- |
| [MenuChangeEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/MenuChangeEvent.hx) | | | |
| ---| --- | --- | --- |
| [MenuChangeEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/MenuChangeEvent.hx) | | | |
| ---| --- | --- | --- |
| [NameEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/NameEvent.hx) | | | |
| ---| --- | --- | --- |
| [NoteCreationEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/NoteCreationEvent.hx) | | | |
| ---| --- | --- | --- |
| [NoteCreationEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/NoteCreationEvent.hx) | | | |
| ---| --- | --- | --- |
| [NoteUpdateEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/NoteUpdateEvent.hx) | | | |
| ---| --- | --- | --- |
| [PauseCreationEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/PauseCreationEvent.hx) | | | |
| ---| --- | --- | --- |
| [PlayAnimEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/PlayAnimEvent.hx) | | | |
| ---| --- | --- | --- |
| [PointEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/PointEvent.hx) | | | |
| ---| --- | --- | --- |
| [RatingUpdateEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/RatingUpdateEvent.hx) | | | |
| ---| --- | --- | --- |
| [ResizeEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/ResizeEvent.hx) | | | |
| ---| --- | --- | --- |
| [SimpleNoteEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/SimpleNoteEvent.hx) | | | |
| ---| --- | --- | --- |
| [StateEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/StateEvent.hx) | | | |
| ---| --- | --- | --- |
| [StrumCreationEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/StrumCreationEvent.hx) | | | |
| ---| --- | --- | --- |
| [WeekSelectEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/scripting/events/WeekSelectEvent.hx) | | | |
| ---| --- | --- | --- |

unfinished
