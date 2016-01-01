``` c++
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

double power(double base, unsigned int exponent) {
	if(!exponent) return 1.0;
	double val = power(base, exponent>>1);
	return (exponent&1)? base*val*val : val*val;
}

int main(int argc, char **argv) {
    double base = atof(argv[1]);
    unsigned int exponent = atoi(argv[2]);
    printf("%lf^%u = %lf\n", base, exponent, power(base, exponent));
}
```