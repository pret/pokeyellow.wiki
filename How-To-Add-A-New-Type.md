This tutorial will go over how to add a new type. As an example, we'll be adding the Dark type.


## Contents

1. [Define a type constant](#1-define-a-type-constant)


## 1. Define a type constant

Edit [constants/type_constants.asm](https://github.com/pret/pokeyellow/blob/master/constants/type_constants.asm):

```diff
     ; Elemental types
     NORMAL   EQU $00
     ...
     ICE      EQU $19
     DRAGON   EQU $1A
+    DARK     EQU $1B
```