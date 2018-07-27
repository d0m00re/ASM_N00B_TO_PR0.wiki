## detecter l aslr:

cat /proc/sys/kernel/randomize_va_space

## supression des protections:

gcc -n32 -fno-stack-protector -z execstack bof.c -o bof

## check differentes information sur le binaire:

readelf -l bof