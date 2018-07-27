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