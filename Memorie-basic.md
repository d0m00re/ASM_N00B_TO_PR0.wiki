Declarer une variable sur la stack:

char string[20] = "cocuou";

Declarer une variable dans la heap:

test = (char *) malloc(10);

strcpy(test, "coucou");

(gdb) x/10s *((char **)environ) - 0x10
