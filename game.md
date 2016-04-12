`<game/>` creates a `Phaser.Game`. It must be the root native component. This means that it can
be rendered under your own components (React classes that you create), but it should not be
nested under any other react-phaser node.





### Constructor properties

These properties are used only when the game is first created; they are not updated on later renders.

|Property|Notes|
|---|---|
|`width`|Game width|
|`height`|Game height|
|`assets`|A map between asset keys and their definition. See below for more information.|



### Assets

If your game requires to load external assets, they can be requested them by setting
property `assets` in the `<game>` node.

`assets` must be an object with the following format:

```javascript
{
    [assetKey]: {
        type: [type],
        {... type specific parameters}
    },
    ...
}
```

Currently two types are supported:

- `image`. Loads an image to the asset cache. Parameters:
    - `src`: image URL.
- `spritesheet`: Loads an sprite sheet. Parameters:
    - `src`: image URL.
    - `width`: Frame width
    - `height`: Frame height

[This example code](/evilfer/react-phaser/blob/master/src/examples/part5.js)
shows how to preload external assets.

Additionally it is possible to create assets using graphics. See
[`<assets>`](/evilfer/react-phaser/wiki/assets) for more information.

