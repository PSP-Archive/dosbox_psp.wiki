Example of a batch file to launch the game Alley Cat:

```

@core=dynamic
@aspect=true
@cycles=sync
@frameskip = 0

cd Games\alleycat

INPUTMAP up up
INPUTMAP right right
INPUTMAP down down 
INPUTMAP left left
INPUTMAP triangle k
INPUTMAP square h
INPUTMAP cross y
INPUTMAP circle t
INPUTMAP ltrigger n
INPUTMAP rtrigger a
INPUTMAP start enter
INPUTMAP select esc 

INPUTMAP analog mouse

INPUTMAP exec cat.exe
```