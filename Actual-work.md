Comprendre en pronfondeur l asm, pour cela je vais etudier chaque notion en profondeur, de la plus noobesque a la plus hard :)

On commence par la https://beta.hackndo.com/assembleur-notions-de-base/
--
debut de synthese:

## synthaxe:

Structure commune:

OPERATION [ARG1 [, ARG2]]

intel : utilisé sous windows generalement
AT&T : utilisé sous Unix generalement

## ordre des parametre:

intel : mov eax, 42

AT&T : mov $42, %eax