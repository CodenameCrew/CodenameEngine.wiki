Events called through functions, should be simple? i think idk man i'm not even close to done writing all this lmaoo

NOTE: all events can be cancelled by using `event.cancel();` EXCEPT for when you are using `function onGetCamPos()`.

## Example of Usage
```hx
function onPlayerHit(event:NoteHitEvent) {
  event.animSuffix = "-alt"; // each note hit plays `animation`-alt
}
```

# [AmountEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/AmountEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| amount | int | Amount lmao |

# [CamMoveEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/CamMoveEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| position | FlxPoint | Final camera position. |
| strumLine | StrumLine | Currently focused strumline. |
| focusedCharacters | int | Number of focused characters. |

# [CountdownEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/CountdownEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| swagCounter | int | At which count the countdown is. Normally goes 0-1-2-3-4 unless `PlayState.instance.introLength` is changed. |
| volume | float | Volume at which the intro countdown sound will play. |
| soundPath | string | Path of the intro sound that'll be played. |
| spritePath | string | Path to the sprite path that'll be shown. |
| scale | float | Scale of the sprite. |
| antialiasing | bool | Whenever antialiasing is enabled or not. |
| sprite | FlxSprite | Created sprite, only available in `onPostCountdown`. |
| spriteTween | FlxTween | Created tween for the sprite, only available in `onPostCountdown`. |
| sound | FlxSound | Created sound, only available in `onPostCountdown`. |

# [DanceEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/DanceEvent.hx) 
| Argument | Type | Description |
| --- | --- | --- |
| danced | bool |  |

# [DirectionAnimEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/DirectionAnimEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| animName | string | Default animation that will be played. |
| direction | int | In which direction the animation will be played. |
| suffix | string | The suffix of the animation (ex: `"-alt"`) - Defaults to `""`. |
| context | PlayAnimContext | Context of the animation. Is either equal to `SING` or `MISS`. |
| reversed | bool | Whenever the animation will play reversed or not. |
| frame | int | At what frame the animation will start playing. |
| animName | string | Default animation that will be played. |
| force | bool | Whether to force the animation. |

# [DiscordPresenceUpdateEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/DiscordPresenceUpdateEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| presenceData | DiscordPresenceOptions OR Dynamic | Object containing all of the data for the presence. |

# [DrawEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/DrawEvent.hx)
nothing yet :/

# [EventGameEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/EventGameEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| event | ChartEvent | I have seen the word "event" too many times. |

# [FreeplayAlphaUpdateEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/FreeplayAlphaUpdateEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| idleAlpha | float | The alpha when nothing is playing and isn't selected. |
| idlePlayingAlpha | float | The alpha when something is playing and isn't selected. |
| selectedAlpha | float | The alpha when nothing is playing and selected. |
| selectedPlayeingAlpha | float | The alpha when something is playing and selected. |
| lerp | float | The lerp of the alpha. |

# [FreeplaySongSelectEvent‎](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/FreeplaySongSelectEvent‎.hx)
| Argument | Type | Description |
| --- | --- | --- |
| song | string | Song name that is about to be played. |
| difficulty | string | Difficulty name. |
| opponentMode | bool | Whether opponent mode is enabled. |
| coopMode | bool | Whether coop mode is enabled. |

# [InputSystemEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/InputSystemEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| pressed | array<bool> | Array containing whenever a specific control is pressed or not. For example, `pressed[0]` will return whenever the left strum was pressed. |
| justPressed‎ | array<bool> | Array containing whenever a specific control is pressed (not hold) this frame or not. For example, `justPressed[0]` will return whenever the left strum was just pressed. |
| justReleased | array<bool> | Array containing whenever a specific control was released this frame or not. For example, `justReleased[0]` will return whenever the left strum was just released. |
| strumLine | StrumLine | Strumline in which the input is being processed. |
| strumLineID | int | ID of the Strumline. |

# [MenuChangeEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/MenuChangeEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| oldValue | int | Value before the change. |
| value | int | Value after the change. |
| change | int | Amount of change. |
| playMenuSFX | bool | If the menu SFX should be played. |

# [NameEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/NameEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| name | string | Name! |

# [NoteCreationEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/NoteCreationEvent.hx)
| Argument | Type | Description |
| --- | --- | --- |
| note | Note | The note being created. |
| strumID | int | ID of the strum. |
| noteType | string | Note Type (ex. `"Hurt Note"`). |
| noteTypeID | int | ID of the Note Type. |
| strumLineID | int | ID of the strumline the note is made for. |
| mustHit | bool | If the note needs to be hit by the player. |
| noteSprite | string | Note sprite. |
| noteScale | float | Note scale. |
| animSuffix | string | Sing animation suffix. `"-alt"` for alt anim or `""` for normal notes.|

# [NoteHitEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/NoteHitEvent.hx)

# [NoteMissEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/NoteMissEvent.hx)

# [PauseCreationEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/PauseCreationEvent.hx)

# [PlayAnimEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/PlayAnimEvent.hx)

# [PointEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/PointEvent.hx)

# [RatingUpdateEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/RatingUpdateEvent.hx)

# [ResizeEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/ResizeEvent.hx)

# [SimpleNoteEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/SimpleNoteEvent.hx)

# [StateEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/StateEvent.hx)

# [StrumCreationEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/StrumCreationEvent.hx)

# [WeekSelectEvent](https://github.com/YoshiCrafter29/CodenameEngine/blob/main/source/funkin/backend/scripting/events/WeekSelectEvent.hx)

unfinished obv lmao