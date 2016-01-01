``` c++
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

double power(double base, unsigned int exponent) {
    double result=1.0;
    for(unsigned int n=0; n<exponent; n++) {
        result *= base;
    }
    return result;
}

int main(int argc, char **argv) {
    double base = atof(argv[1]);
    unsigned int exponent = atoi(argv[2]);
    printf("%lf^%u = %lf\n", base, exponent, power(base, exponent));
}
```