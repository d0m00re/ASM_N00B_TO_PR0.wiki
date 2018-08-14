GOT : table d'addresse stocker dans la section data

Celle ci permet de faire le lien vers l'emplacement réel d'une fonction(printf):

Région mappées dans l'espace mémoire de l’exécutable:
```
(gdb) info files

0x080482e4 - 0x08048314 is .init
0x08048314 - 0x08048374 is .plt
0x08048380 - 0x0804852c is .text
0x0804852c - 0x08048548 is .fini
0x08048548 - 0x0804856f is .rodata
0x08048570 - 0x08048574 is .eh_frame
0x08049574 - 0x0804957c is .ctors
0x0804957c - 0x08049584 is .dtors
0x08049584 - 0x08049588 is .jcr
0x08049588 - 0x08049658 is .dynamic
0x08049658 - 0x0804965c is .got
0x0804965c - 0x0804967c is .got.plt
0x0804967c - 0x08049688 is .data
0x08049688 - 0x0804968c is .bss

0x08049818 - 0x08049840 is .got.plt : contient les fonction systèmes
```

https://www.segmentationfault.fr/linux/role-plt-got-ld-so/