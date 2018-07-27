## detecter l aslr:

cat /proc/sys/kernel/randomize_va_space

## supression des protections:

gcc -n32 -fno-stack-protector -z execstack bof.c -o bof

## check differentes information sur le binaire:

readelf -l bof


---
Mise en place de l exploitation

./bof fsdfjsdjfdsfjdgfdlkgfdfdkhgjkfdljgdfglkjdfjklgjdljkgdjklfglkjdflkjgdjlgldfljkgdljfglkjdkgldjgdllgdljkjkdf

Utilisation de gdb:

gdb bof

r $(perl -e 'print "A"*100') // permet d automatiser le processus de la generation de la chaine

GDB indique l adresse invalide.

Placer une breakpoint au niveau d epb(prologu)

b *0x565555d0 ou r *main

Placer un breakpoint sur la fonction qui crash ici strcpy

b *0x565555ec


--

dumpargs : permet de connaitre les arguments d une fonction.

https://www.youtube.com/watch?v=V7Gdc32XRhA


