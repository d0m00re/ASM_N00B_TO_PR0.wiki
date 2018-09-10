```
   0x08048538 <+15>:	cmp    DWORD PTR [ebp+0x8],0x3 // argc

   0x0804857c <+83>:	mov    eax,DWORD PTR [ebp+0xc] // emplacement of argv
   0x0804857f <+86>:	add    eax,0x8 // argv[2]


   0x0804855c <+51>:	mov    eax,DWORD PTR [ebp+0xc] // emplacement of argv
   0x0804855f <+54>:	add    eax,0x4 //argv[1]


# get argv[0] and store into $eax register
   0x0804855c <+51>:	mov    eax,DWORD PTR [ebp+0xc]
   0x0804855f <+54>:	add    eax,0x4
   0x08048562 <+57>:	mov    eax,DWORD PTR [eax]

```