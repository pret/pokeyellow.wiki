Enable Pikachu Surfing Minigame

Don’t have Pokemon Stadium? Want to do the Pikachu Surfing minigame? This is quite an easy fix! There are 2 main ways:

WAY ONE: Allow pikachu to learn surf by HMs:

Go to: data/pokemon/base_stats/pikachu.asm
```diff
-	     SUBSTITUTE,   FLASH
+	     SUBSTITUTE,   FLASH,        SURF,
```

WAY TWO: Disable the check for if pikachu knows surf or not. This way any pikachu caught in your game will be able to do the surfing minigame, but a pikachu traded in from another person's game will not. Code by SatoMew:

Go to: /scripts/SummerBeachHouse.asm and copy-paste this in to the relevant spot: 

```diff
SurfinDudeText:
    text_asm
    ld a, [wd472]
    bit 7, a
    jr nz, .next
    ld hl, .SurfinDudeText4
    call PrintText
    jr .done
...

SummerBeachHouseSign4Text:
    text_asm
    ld a, 1
    ld [wDoNotWaitForButtonPressAfterDisplayingText], a
    ld a, [wd472]
    bit 7, a
    jr z, .asm_f2369

...

SatoMew’s advice: “I'd advise changing the 3 "bit 6"'s before this section from 6 to 7 as well”.

Happy surfin'!