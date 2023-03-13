All credits go to Vortiene for having me guided through this, and all mistakes&errors are to be attributed to me.

This is a 2-step simple procedure:

1) open `home/header.asm` and modify the following:
```diff
SECTION "rst0", ROM0[$0000]
-	rst $38
+_Bankswitch::
+    jp Bankswitch
```

2) open `macros/farcall.asm` and modify the following:
```diff
MACRO farcall
	ld b, BANK(\1)
	ld hl, \1
-	call Bankswitch
+	rst _Bankswitch
ENDM

MACRO callfar
	ld hl, \1
	ld b, BANK(\1)
-	call Bankswitch
+	rst _Bankswitch
ENDM
```

Done :) This should free at least ("citation needed") $60 = 96 bytes. Not bad.