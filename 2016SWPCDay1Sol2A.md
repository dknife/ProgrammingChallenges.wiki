``` c++
#include <stdio.h>
#include <stdlib.h>

unsigned int fact(unsigned int n) {
    return n>1?fact(n-1)*n:1;
}

int main(int argc, char **argv) {
    unsigned int n = atoi(argv[1]);
    printf("%u!=%u\n", n, fact(n));
}
```