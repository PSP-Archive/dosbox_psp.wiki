Input maps are entries added to batch files or to dosbox.config to change key bindings. 

Syntax: 

- `INPUTMAP [PSP INPUT VALUE] [PC INPUT VALUE]` 

- `INPUTMAP analog mouse` : to use the PSP's analog stick as mouse.
- `INPUTMAP analog joystick` : to use the analog stick as a joystick. Useful for Prince of Persia, for instance.

To apply the inputmap, the last line must be as follows: 

`INPUTMAP EXEC programName.exe`

# Inputs table

| PSP input | Value | PC input | Value |
|---|---|---|---|
|dpad up| up|up arrow|up|
|dpad down| down|down arrow|down|
|dpad left| left|left arrow|left|
|dpad right|right| right arrow| right|
|analog control|analog|joystick|joystick|
|square|square|left-ctrl| lctrl|
|cross| cross| left-alt|lalt|
|triangle|triangle|enter| enter|
|square|square|space| space|
|left trigger|ltrigger|F5|f5|
|right trigger| rtrigger|escape|esc|
|select|select|Page Up| pgup|
|start| start| Page Down| pgdown|
|||mouse| mouse|
|||left mouse button| button1|
|||right mouse button|button2|