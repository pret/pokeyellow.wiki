How To Add A New Item

This tutorial will go over how to add a new normal item. As an example, we'll be adding the pearl.
**Contents**

    Define a ITEM Constant
    Give the ITEM a Name
    Give the ITEM a Price

**1. Define a ITEM Constant**

Edit constants/item_constants.asm:

const_value = 1

       const MASTER_BALL   ; $01
       const ULTRA_BALL    ; $02
       ...
       const FLOOR_B4F     ; $61
       ...
+      const PEARL         ; $62

**2. Give The ITEM a Name**

Edit text/item_names.asm

       ItemNames:
       db "MASTER BALL@"
       db "ULTRA BALL@"
       ...
       db "B4F@"
       ...
+      db "PEARL@"

**3. Give the ITEM a Price**

Edit data/item_prices.asm

       ItemPrices:
       money 0     ; MASTER_BALL
       money 1200  ; ULTRA_BALL
       ...
       money 0     ; FLOOR_B4F
       ...
+      money 1400  ; PEARL

And that's it! You've added a new normal ITEM into the game.