`<input>` configures the game input. It must be a child of
[`<game>`](/evilfer/react-phaser/wiki/game), and there must be at most one
`<input>` node.

### Properties

|Property|Notes|
|---|---|
|`pointers`|Number of input pointers (default: 2)|
|`onDown`|Callback for the onDown event. Receives two parameters:<ol><li>`pointer`: the pointer object that caused the event</li><li>`context`: shared [context](/evilfer/react-phaser/wiki/context) for react-phaser callbacks</li></ol>
|`onUp`|Callback for the onUp event. Receives two parameters:<ol><li>`pointer`: the pointer object</li><li>`context`: shared [context](/evilfer/react-phaser/wiki/context)</li></ol>
|`onTap`|Callback for the onTap event. Receives two parameters:<ol><li>`pointer`: the pointer object</li><li>`context`: shared [context](/evilfer/react-phaser/wiki/context)</li></ol>
|`onHold`|Callback for the onHold event. Receives two parameters:<ol><li>`pointer`: the pointer object</li><li>`context`: shared [context](/evilfer/react-phaser/wiki/context)</li></ol>
|`keys`|An object mapping [key names](/evilfer/react-phaser/wiki/context#keys) to Phaser key codes. E.g.:`{p:Phaser.KeyCode.P}`. The mapped keys are added to Phaser's keyboard input|
|`cursors`|If `true`, adds [cursors](/evilfer/react-phaser/wiki/context#cursors) to Phaser's keyboard input|
|`onInput`|A callback function invoked during the game `update` method. It receives the shared [context](/evilfer/react-phaser/wiki/context)¬

In addition to the `keys` property, `<input>` nodes can have [`<key>`](/evilfer/react-phaser/wiki/key) children, which
allow to define key-specific event listeners.
