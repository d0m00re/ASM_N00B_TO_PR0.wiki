Une pile c'est quoi(LIFO : lastin, first out)? https://fr.wikipedia.org/wiki/Pile_(informatique)

* structure de donnee, premier element arriver, premier sorti

Les microprocesseur gere nativement la pile

## Microprocesseur : 

```
"Un microprocesseur" est un processeur dont tous les composants ont été suffisamment miniaturisés pour être 
regroupés dans un unique boitier. Fonctionnellement, le processeur est la partie d’un ordinateur qui exécute les instructions et traite les données des programmes.
```

## Stack en assembleur:

instruction push et pop permette d'empiler ou de depiler des data de la pile/stack.
La stack empile ses elements vers le bas (pile inversee).
Le dernier aura donc l adresse la plus petite.

### Struture de la stack:
0xFFFFFFFF
  MAPPING DU NOYAU
  PILE
   |
   v
  LIBRAIRIES
   ^
   |
  Tas

  Bss

  Donnees

  Texte

  Espace Reserve

0x0000000
