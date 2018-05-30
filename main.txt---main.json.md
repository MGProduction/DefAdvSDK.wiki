This is the script file that contains all the game logic and definition, apart from rooms definition. You can edit main.txt (in advsrc folder) and use acompiler to create main.json (in Defold project folder), or you can edit directly main.json (in Defold project folder)

Its sections are:

**general**

**config**/**debugconfig**

Here you can specify

    **starting**: < startingroom >

    **baseset**: < initial set variables list - comma separated >

    **baseinventory**: < initial object list - comma separated >

**actors**
In this section you must define the actors lists, setting name, description, icon and default behaviors for verbs. Example:

**objects**
In this section you must define the inventory objects lists, setting name, description, icon and default behaviors for verbs. Example:

	note: 

		desc: note

		icon:icon_note

		fulldesc:It's a piece of paper with some numbers on it: 1234

		usewith_all:

			say:I don't think to understand your request, sorry

**actions**
In this section you can insert script code that you want to use more than once (a sort of functions collection)

**locations**
All the other section-like elements of the main script are location-related. There you'll define script code for the first time you reach that place, for the script you want to be executed when you enter this place from other specific location, and the script code for the objects handling of that room (or happening in that room). Example:
example:

hall:

	_:

		onfirst:

			setpos: -32,185

			moveto: 45,185

			say: Welcome! This is a short demo of a preliminary version of DefAdvSDK

			say: A simple Adventure Game SDK for Defold, made by Marco Giorgini

			say: Fell free to move around and try to interact with the few objects/locations in this demo

	_from:

		room1:

			setpos: 163,185

		room2:

			setpos: 456,185					

	left_door:

		lookat:

			say: It's just a door, leading to room 1. It's unlocked

		use:

			say: It's not locked. Just walk in to enter room 1