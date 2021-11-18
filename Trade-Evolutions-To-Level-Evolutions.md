This tutorial will go over how to change evolutions that happen through trading into evolutions that happen at level 36.

Edit [data/pokemon/evos_moves.asm](../blob/master/data/pokemon/evos_moves.asm)

## Kadabra - Alakazam

```diff
Mon064_EvosMoves:
;KADABRA
;Evolutions
-	db EV_TRADE,1,ALAKAZAM
+	db EV_LEVEL,36,ALAKAZAM
```

## Graveler - Golem

```diff
Mon075_EvosMoves:
;GRAVELER
;Evolutions
-	db EV_TRADE,1,GOLEM
+	db EV_LEVEL,36,GOLEM
```

## Machoke - Machamp

```diff
Mon067_EvosMoves:
;MACHOKE
;Evolutions
-	db EV_TRADE,1,MACHAMP
+	db EV_LEVEL,36,MACHAMP
```

## Haunter - Gengar

```diff
Mon093_EvosMoves:
;HAUNTER
;Evolutions
-	db EV_TRADE,1,GENGAR
+	db EV_LEVEL,36,GENGAR
```

Done!