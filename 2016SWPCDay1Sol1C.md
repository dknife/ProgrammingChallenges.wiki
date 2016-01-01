``` c++

#include <stdio.h>
#include <stdlib.h>

int half_Or_TriplePlusOne(int level, unsigned int n) { 
 	if(n==1) return level;    
	n = (n%2)?3*n+1:n>>1;    
	return half_Or_TriplePlusOne(level+1, n);
}
int main(int argc, char **argv) {       
    unsigned int i, j;
    printf("input two numbers : ");
    scanf("%u", &i);
    scanf("%u", &j);

    if(i>j) { unsigned int t = i; i=j; j=t; }

    unsigned int maxCycle=1;

    for(int k=i; k<=j; k++) {
        
        unsigned int cycle = half_Or_TriplePlusOne(1, k);
        if(cycle>maxCycle) maxCycle=cycle;
    }

    printf("%u %u %u\n", i, j, maxCycle);
}
```