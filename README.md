sudo apt update && sudo apt install -y valgrind

cat << 'EOF' > hello.c
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
EOF

gcc -E hello.c -o hello.i
gcc -S hello.i -o hello.s
gcc -c hello.s -o hello.o
gcc hello.o -o hello
ls -lh hello.c hello.i hello.s hello.o hello
