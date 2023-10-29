This is documentation for maintaining Storyline's scaling and animation databases.

_This assumes Debug mode has been enabled in Options > AddOns > Storyline > Miscellaneous options (Bottom checkbox)._

## Scaling database

This database handles custom sizes and/or positions of models that don't fit with the default parameters.

**It is recommended to override customHeightDB and customPersonalDB with {} in the `logic.lua` file to avoid personal SavedVariables from interfering with testing.**

When encountering an ill-fitting model, you can adjust the parameters of the model by pressing a modifier key and interacting with the model.
- Ctrl + Click: Vertical translation
- Ctrl + Mouse Wheel: Rotation
- Alt + Click: Horizontal translation
- Alt + Mouse Wheel: Zoom

You can then click on "Dump target" above the textbox bottom-right to display the corresponding parameters. Parameters matching the default are excluded from this.

The content of the textbox must be added to the `PLACEMENT_PROPERTIES` table in `lib\TRP-Anim-DB\ScalingDB.lua`, preferably with a comment indicating the name of the NPC and the type of model it is, if not unique.

## Animation database

This database handles custom animation timings for models failing to play their animations correctly using Blizzard's API (the API returns the animation as finished immediately after starting it).

When encountering a model failing to play an animation during quest text, it should first be tested whether the model has a talking animation by clicking the Talk button on the debug menu. If the model plays the animation, the database must be modified.

You can click on "Dump target" above the textbox bottom-right to display its model ID on the first line. Other lines can be ignored.

This ID must be added as an entry in the `ANIMATION_SEQUENCE_DURATION_BY_MODEL` table in `lib\TRP-Anim-DB\AnimDB.lua`, preferably with a comment indicating the name of the NPC and the type of model it is, if not unique.

The value associated with this ID must be a table containing at least the `TALK_ID` key, with a value corresponding to the duration of the matching animation. The timing must be set so that the next animation (or idle animation if the sequence has ended) should play as soon as the previous one ends.

**The model ID must also be added as a number to the `MANUALLY_ANIMATED_MODELS` table in `PlayerModelMixin.lua`.**