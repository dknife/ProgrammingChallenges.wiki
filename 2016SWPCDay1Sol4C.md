``` c++
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv) {
    unsigned long int p=1, pp=1;
    unsigned long int res;
    int n = atoi(argv[1]);
    
    for(int i=2; i<=n; i++) {
        res = p+pp;
        pp=p; p=res;
    }
    printf("fibo[%lu] = %lu\n", n, res);
}
```