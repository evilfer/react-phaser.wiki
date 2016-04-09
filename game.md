# game

`<game/>` creates a `Phaser.Game`. It must be the root native component. This means that it can
be rendered under your own components (React classes that you create), but it should not be
nested under any other react-phaser node.





### Constructor properties

These properties are used only when the game is first created; they are not updated on later renders.

|Property|Notes|
|---|---|
|`width`|Game width|
|`height`|Game height|
|`assets`|A map between asset keys and their definition. See [below](#assets) for more information.|


