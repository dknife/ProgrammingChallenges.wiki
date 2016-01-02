``` c++
#include <stdio.h>
#include <stdlib.h>

unsigned int fibo(unsigned int n) {
    if(n<2) return 1;
    return fibo(n-1)+fibo(n-2);
}

int main(int argc, char **argv) {
    printf("fibo[%d] = %d\n", atoi(argv[1]), fibo(atoi(argv[1])));
}
```