`<renderimage>` creates an image or spritesheet into the asset cache; it is rendered using
a graphics object. Nodes of this type can only be created under an [`<assets>`](/evilfer/react-phaser/wiki/assets)
node.

[This example code]() shows how to render a sprite sheet that can be later used in a button.


### Properties

|Property|Notes|
|---|---|
|`assetKey`|Texture identifier in Phaser cache|
|`frameWidth`|(Optional) frame width for spritesheets|
|`frameHeight`|(Optional) frame height for spritesheets|

If either `frameWidth` or `frameHeight` are defined, a spritesheet will be created,
using these parameters (defaulting to the rendered graphics width/height) as frame size.
Otherwise, an image will be created.

### Rendering

A `<renderimage>` can be rendered using the same children nodes as a [`<graphics>`](/evilfer/react-phaser/wiki/rendertexture)
node:

- [`<rect>`](/evilfer/react-phaser/wiki/rect)
- [`<circle>`](/evilfer/react-phaser/wiki/circle)
- [`<line>`](/evilfer/react-phaser/wiki/line)
- [`<shape>`](/evilfer/react-phaser/wiki/shape)

