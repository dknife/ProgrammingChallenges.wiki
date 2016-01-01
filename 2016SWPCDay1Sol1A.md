``` c++
#include <stdio.h>

int main(int argc, char **argv) {
    unsigned int i, j;
    printf("input two numbers : ");
    scanf("%u", &i);
    scanf("%u", &j);
    
    if(i>j) { unsigned int t = i; i=j; j=t; }
    
    unsigned int maxCycle=1;
    
    for(int k=i; k<=j; k++) {
        unsigned int number = k;
        unsigned int cycle = 1;
        while (number != 1) {
            if(number%2) number=3*number+1;
            else number=number/2;
            cycle++;
        }
        if(cycle>maxCycle) maxCycle=cycle;
    }
    
    printf("%u %u %u\n", i, j, maxCycle);
}
``` c++