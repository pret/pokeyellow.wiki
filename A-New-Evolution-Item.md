How To Add A New Evolution Item


This tutorial will go over how to add a new normal item. As an example, we'll be adding the metal_coat.

## Contents

1. [Define a ITEM Constant](#1-define-a-item-constant)
2. [Give the ITEM a Name](#2-give-the-item-a-name)
3. [Give the ITEM a Price](#3-give-the-item-a-price)
4. [Give the ITEM a effect](#4-give-the-item-a-effect)
5. [Lets give the ITEM the effect to use in Menu](#5-lets-give-the-item-the-effect-to-use-in-menu)

## 1. Define a ITEM Constant

Edit [constants/item_constants.asm](../blob/master/constants/item_constants.asm):

```diff
     const_value = 1

	const MASTER_BALL   ; $01
	const ULTRA_BALL    ; $02
	const GREAT_BALL    ; $03
        ...
        const FLOOR_B4F     ; $61
+       const METAL_COAT    ; $62
```
## 2. Give The ITEM a Name

Edit [text/item_names.asm](../blob/master/text/item_names.asm):

```diff
       ItemNames:
       db "MASTER BALL@"
       db "ULTRA BALL@"
       ...
       db "B4F@"
+      db "METAL COAT@"
```

## 3. Give the ITEM a Price

Edit [data/item_prices.asm](../blob/master/data/item_prices.asm):

```diff
       ItemPrices:
       money 0     ; MASTER_BALL
       money 1200  ; ULTRA_BALL
       ...
       money 0     ; FLOOR_B4F
+      money 2100  ; METAL_COAT
```

## 4. Give the ITEM a effect

Edit [engine/item/items.asm](../blob/master/engine/item/items.asm):

```diff
       UseItem_:
	       ld a, 1
	       ld [wActionResultOrTookBattleTurn], a ; initialise to success value
               ...
       ItemUsePtrTable:
	       dw ItemUseBall       ; MASTER_BALL
	       dw ItemUseBall       ; ULTRA_BALL
               ...
               dw ItemUsePPRestore  ; MAX_ELIXER
+              dw UnusableItem      ; FLOOR_B2F
+              dw UnusableItem      ; FLOOR_B1F
+              dw UnusableItem      ; FLOOR_1F
+              dw UnusableItem      ; FLOOR_2F
+              dw UnusableItem      ; FLOOR_3F
+              dw UnusableItem      ; FLOOR_4F
+              dw UnusableItem      ; FLOOR_5F
+              dw UnusableItem      ; FLOOR_6F
+              dw UnusableItem      ; FLOOR_7F
+              dw UnusableItem      ; FLOOR_8F
+              dw UnusableItem      ; FLOOR_9F
+              dw UnusableItem      ; FLOOR_10F
+              dw UnusableItem      ; FLOOR_11F
+              dw UnusableItem      ; FLOOR_B4F
+              dw ItemUseEvoStone   ; METAL_COAT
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
+             db METAL_COAT
	      db $ff
```

And that's it! You've added a new evolution ITEM into the game.