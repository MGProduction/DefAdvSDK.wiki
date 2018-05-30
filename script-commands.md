### Audio
**playsound**: < sound >

Play < sounds >

**playmusic**: < music >

Play < music > or stop music if < music > is "" or _

### Dialog system
**say**: < text >

Write < text > on screen, waiting for a time releated to its length

**declare**: < text >

Write < text > on screen, waiting for a longer time (you can skip it clicking on screen)

**saycolor**: < white|blue|yellow >

Change color for say or declare commands

### Movement (in room)
**setpos**: < x,y >

Set the position on screen of the player

**moveto**: < x,y >

Move the player to a specific position on screen

### Movement (to room)
**loadroom**: < room >	

Unload the current room, and load the selected one	

### Animation
**setanim**: < animname >

Set the animation/frame for the selected actor (or the player, as default)

**showobj**: < roomobject >

Show an hidden < roomobject >

**hideobj**: < roomobject >

Hide a visible < roomobject >

### Timing
**wait**: < milliseconds >

Wait for < milliseconds > (a click skip this command)

### Memory and Inventory
**set**: < variable >

Define a specific variable

**unset**: < variable >

Undefine a specific variable

**take**: < object >

Take a specific object and put it on the inventory (if the object is also a roomobject you need also to hide it).  Object must exist in the objects sections of the game.

**drop**: < object >

Remove a specific object from the inventory (if the object is also a roomobject you need also to show it, if it's the case). Object must exist in the objects sections of the game.

### Conditional expressions
**ifset**: < variable >

Check if < variabl e> is set

**ifnotset**: < variable >

Check if < variable > is not set

**ifhave**: < object >

Check if < object > is in your inventory

**ifdonthave**: < object >

Check if < object > is not in your inventory

**else**

**endif**

Note: you can nest if else endif

    ifhave: aaa

        ifhave: bbb

                 moveto: 100,10

        else:

                 moveto: 150,10

        endif:

    else:

        say: I cannot reach it because I miss aaa

    endif:

### Others (undocumented)
**setblock**

**unsetblock**

**stop**

**select**

**setstartingpos**

**setroom**

**goto**
