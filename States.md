# PlayState

Static variables, methods, etc. can be seen [here](https://fnf-cne-devs.github.io/docs/funkin/game/PlayState.html).

## PlayState Script Functions

onRatingUpdate([RatingUpdateEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/RatingUpdateEvent.hx))

create()

onPreGenerateStrums([AmountEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/AmountEvent.hx))

onPostGenerateStrums([AmountEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/AmountEvent.hx))

postCreate()

onStartCountdown([CancellableEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/CancellableEvent.hx))

onPostStartCountdown()

onCountdown([CountdownEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/CountdownEvent.hx))

onSongStart()

onStartSong()

destroy()

onSubstateOpen([StateEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/StateEvent.hx))

onSubstateClose([StateEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/StateEvent.hx))

onFocus()

onFocusLost()

onVocalsResync()

onGamePause([CancellableEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/CancellableEvent.hx))

update(elapsed:Float)

onCameraMove([CamMoveEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/CamMoveEvent.hx))

postUpdate(elapsed:Float)

draw([DrawEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/DrawEvent.hx))

postDraw([DrawEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/DrawEvent.hx))

onEvent([EventGameEvent](https://github.com/FNF-CNE-Devs/CodenameEngine/blob/main/source/funkin/backend/scripting/events/EventGameEvent.hx))