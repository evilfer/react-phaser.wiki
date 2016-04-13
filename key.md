`<key>` adds a key to the game keyboard input. It must be a child of
[`<input>`](/evilfer/react-phaser/wiki/game).

### Properties

|Property|Notes|
|---|---|
|`keyCode`|Phaser key code, e.g. `Phaser.KeyCode.P`|
|`keyName`|Name given to the key object for callbacks (see [cursor key names](/evilfer/react-phaser/wiki/context#keys))|
|`onDown`|Callback for the onDown event. Receives two parameters:<ol><li>`key`: the key object that caused the event</li><li>`context`: shared [context](/evilfer/react-phaser/wiki/context) for react-phaser callbacks</li></ol>
|`onUp`|Callback for the onUp event. Receives two parameters:<ol><li>`key`: the key object</li><li>`context`: shared [context](/evilfer/react-phaser/wiki/context)</li></ol>
|`onHoldCallback`|Callback for the onHold event. Receives two parameters:<ol><li>`key`: the key object</li><li>`context`: shared [context](/evilfer/react-phaser/wiki/context)</li></ol>

