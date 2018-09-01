Synthaxe AT:
```
mov [source], [cible] | copie des data de source vers cible
lea [source], [cible] | copie de l adresse contenu dans le registre ( adresse de la varibale) dans cible
leave | Set ESP to EBP, then pop EBP. https://c9x.me/x86/html/file_module_x86_id_154.html
and $eax, $eax | AND logic entre les deux registre https://en.wikipedia.org/wiki/TEST_(x86_instruction)

repz | instruction de repetition : Cette instruction est utilisé comme préfixe avec d'autres instructions pour effectuer des répétitions d'instructions jusqu'à ce que ECX = 0(count register) ou tant que l'indicateur ZF = 0.



cmps s1 s2 | compare la premiere source operande avec la seconde

repz cmpd
```