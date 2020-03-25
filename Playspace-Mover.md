This is basically what most of people were using as external program or currently are using as part of steamvr advanced settings, but inside the game. Perks of using this system is that it doesn't affect your playspace area in steam. Everything is bound to the game.

To use in game playspace mover just toggle "Playspace Mover" in Quick Menu on the very left.

By default playspace mover works with right controller menu button only. If you need to reset the playspace to default in game open Movement Menu and click "Reset playspace" button.

**Custom bindings are currently limited to choosing hands it will work with.**

To choose which hand activates playspace mover open ``PlayspaceMover.json`` file located in ``DreamVR\Preferences`` location and change "right" value to one of:
* "right"
* "left"
* "both"

Example of file after edit:
```json
{
  "hand": "both"
}
```