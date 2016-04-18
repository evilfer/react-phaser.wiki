`<state>` adds a `Phaser.State` to the game. One or several state nodes can be definedl
they must be children of the  [`<game>`](/evilfer/react-phaser/wiki/state) node.

Similarly to `<game>` nodes, `<state>` adds a Phaser.State object; the `preload`,
`create` and `update` methods are implemented automatically. The following
children nodes of a `<state>` are initialized during the `create` method:

- [`<input>`](/evilfer/react-phaser/wiki/input)
- [`<sprite>`](/evilfer/react-phaser/wiki/sprite)
- [`<group>`](/evilfer/react-phaser/wiki/group)
- [`<graphics>`](/evilfer/react-phaser/wiki/graphics)


### Properties

These properties are set when the component is first mounted, and updated in later renders, if their value changes.

|Property|Notes|
|---|---|
|`name`|Unique identifier of the node. `<game>` property `stateName` can be used to start the state with the given name.|
