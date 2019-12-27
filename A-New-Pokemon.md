How To Add A Pokemon


This tutorial will go over how to add a new pokemon. As an example, we'll be adding the steelix.

## Contents

1. [Define a POKEMON Constant](#1-define-a-pokemon-constant)
2. [Give the POKEMON a Name](#2-give-the-pokemon-a-name)
3. [Give the POKEDEX a Constant](#3-give-the-pokedex-a-constant)
4. [Give a POKEDEX Entry](#4-give-a-pokedex-entry)
5. [Lets give the ITEM the effect to use in Menu](#5-lets-give-the-item-the-effect-to-use-in-menu)

## 1. Define a POKEMON Constant

Edit [constants/pokemon_constants.asm](../blob/master/constants/pokemon_constants.asm):

```diff
     const_value = 1

	const RHYDON       ; $01
	const KANGASKHAN   ; $02
        ...
        const TANGELA      ; $1E
-       const MISSINGNO_1F ; $1F
+       const STELLIX      ; $1F
```
## 2. Give The POKEMON a Name

Edit [text/monster_names.asm](../blob/master/text/monster_names.asm):

```diff
       MonsterNames:
       db "RHYDON@@@@"
       db "KANGASKHAN"
       ...
       db "TANGELA@@@"
-      db "MISSINGNO."
+      db "STEELIX@@@"
```

## 3. Give the POKEDEX a Constant

Edit [constant/pokedex_constants.asm](../blob/master/constants/pokedex_constants.asm):

```diff
       const_value = 1

       const DEX_BULBASAUR  ; 1
       const DEX_IVYSAUR    ; 2
       ...
       const DEX_MEW        ; 151
+      const DEX_STEELIX    ; 152

- NUM_POKEMON    EQU 151
+ NUM_POKEMON    EQU 152

```

## 4. Add a Pokedex Entry

Edit [data/pokedex_entries.asm](../blob/master/data/pokedex_entries.asm):

```diff
       PokedexEntryPointers:
	     dw RhydonDexEntry
	     dw KangaskhanDexEntry
             ...
	     dw TangelaDexEntry
-	     dw MissingNoDexEntry
+            dw SteelixDexEntry
             ...
      ; string: species name
      ; height in feet, inches
      ; weight in pounds
      ; text entry

 BulbasaurDexEntry:
	db "SEED@"
	db 2,4
	dw 150
	TX_FAR _BulbasaurDexEntry
	db "@"
 IvysaurDexEntry:
	db "SEED@"
	db 3,3
	dw 290
	TX_FAR _IvysaurDexEntry
	db "@"
 ...

 SteelixDexEntry:
	db "SEED@"
	db 3,3
	dw 290
	TX_FAR _IvysaurDexEntry
	db "@"
+
```

## 5. Lets give the ITEM the effect to use in Menu

Edit [engine/menu/start_sub_menus.asm](../blob/master/engine/menu/start_sub_menus.asm):

```diff
       StartMenu_Pokedex:
	       predef ShowPokedexMenu
	       call LoadScreenTilesFromBuffer2 ; restore saved screen
               ...
       ; items which bring up the party menu when used
              UsableItems_PartyMenu:
	      db MOON_STONE
	      db ANTIDOTE
              ...
              db MAX_ELIXER
+             db FLOOR_B2F
+             db FLOOR_B1F
+             db FLOOR_1F
+             db FLOOR_2F
+             db FLOOR_3F
+             db FLOOR_4F
+             db FLOOR_5F
+             db FLOOR_6F
+             db FLOOR_7F
+             db FLOOR_8F
+             db FLOOR_9F
+             db FLOOR_10F
+             db FLOOR_11F
+             db FLOOR_B4F
+             db METAL_COAT
	      db $ff
```

And that's it! You've added a new evolution ITEM into the game.