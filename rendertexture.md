`<rendertexture>` loads a texture into the asset cache; the texture is rendered using
a graphics object. Nodes of this type can only be created under an [`<assets>`](/evilfer/react-phaser/wiki/assets)
node.

### Properties

|Property|Notes|
|---|---|
|`assetKey`|Texture identifier in Phaser cache|

### Rendering

A `<rendertexture>` can be rendered using the same children nodes as a [`<graphics>`](/evilfer/react-phaser/wiki/rendertexture)
node:

- [`<rect>`](/evilfer/react-phaser/wiki/rect)
- [`<circle>`](/evilfer/react-phaser/wiki/circle)
- [`<line>`](/evilfer/react-phaser/wiki/line)
- [`<shape>`](/evilfer/react-phaser/wiki/shape)

