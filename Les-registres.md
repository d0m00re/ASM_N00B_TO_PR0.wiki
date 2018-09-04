**Registre de travail:**

EAX : accumulateur | utilise pour les operations arithmetique

EBX : base |  pointeur de donnee | utilisé pour l'adressage indirect

ECX : compteur | utilise notament pour les boucles(res)

EDX : données | operation arithmetique, operation entree/sortie

** Registre d'offset:**

ESI : source index | utilisé pour les opérations sur les chaines de caracteres

EDI : destination index | utilisé également pour les operation sur les index

EBP : base pointer - reference de la base de la pile

EIP : instruction pointer | non modif dirrectement | pointe vers la prochaine operation a executer

ESP : stack pointer | pointe vers le dernier element depose sur la pile

**Registre de drapeau:**

cf : carry flag | 0

pf : parity flag - 2

af | uxiliary carry flag | 4

zf | zero flag | 6

sf | sign flag | 8

if | interruption flag | 9

df | direction flag | 10

of | overflow flag | 11

http://www.esaracco.fr/documentation/assembly/assembly/le-registre-des-drapeaux.html