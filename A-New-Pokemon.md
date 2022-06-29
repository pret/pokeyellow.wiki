How To Add A Pokemon


This tutorial will go over how to add a new pokemon. As an example, we'll be adding the tangrowth.

## Contents

1. [Define a POKEMON Constant](#1-define-a-pokemon-constant)
2. [Give the POKEMON a Name](#2-give-the-pokemon-a-name)
3. [Give the POKEDEX a Constant](#3-give-the-pokedex-a-constant)
4. [Add a POKEDEX Entry](#4-give-a-pokedex-entry)
5. [Add the POKEDEX Order](#5-add-the-pokedex-order)
6. [Create the new File in Base stats](#6-create-the-new-file-in-base-stats)

## 1. Define a POKEMON Constant

Edit [constants/pokemon_constants.asm](../blob/master/constants/pokemon_constants.asm):

```diff
     const_value = 1

	const RHYDON       ; $01
	const KANGASKHAN   ; $02
        ...
        const TANGELA      ; $1E
-       const MISSINGNO_1F ; $1F
+       const TANGROWTH    ; $1F
```
## 2. Give The POKEMON a Name

Edit [data/pokemon/names.asm](../blob/master/data/pokemon/names.asm):

```diff
       MonsterNames:
       db "RHYDON@@@@"
       db "KANGASKHAN"
       ...
       db "TANGELA@@@"
-      db "MISSINGNO."
+      db "TANGROWTH@"
```

## 3. Give the POKEDEX a Constant

Edit [constant/pokedex_constants.asm](../blob/master/constants/pokedex_constants.asm):

```diff
       const_value = 1

       const DEX_BULBASAUR  ; 1
       const DEX_IVYSAUR    ; 2
       ...
       const DEX_MEW        ; 151
+      const DEX_TANGROWTH  ; 152

- NUM_POKEMON    EQU 151
+ NUM_POKEMON    EQU 152

```

## 4. Add a Pokedex Entry

Edit [data/pokemon/dex_entries.asm](../blob/master/data/pokemon/dex_entries.asm):

```diff
       PokedexEntryPointers:
	     dw RhydonDexEntry
	     dw KangaskhanDexEntry
             ...
	     dw TangelaDexEntry
-	     dw MissingNoDexEntry
+            dw TangrowthDexEntry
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

+ TangrowthDexEntry:
	db "Vine@"
	db 6,7
	dw 2835
	TX_FAR _TangrowthDexEntry
	db "@"
```

## 5. Add the POKEDEX Order

Edit [data/pokemon/dex_order.asm](../blob/master/data/pokemon/dex_order.asm):

```diff
       PokedexOrder:
	      db DEX_RHYDON
	      db DEX_KANGASKHAN
              ...
              db DEX_TANGELA
-	      db 0 ; MISSINGNO.
+             db DEX_TANGROWTH
```

## 6. Create the new File in Base stats

+ [data/base_stats/tangrowth.asm](../blob/master/data/base_stats/tangrowth.asm):

And that's it! You've added a new Pokemon ITEM into the game.