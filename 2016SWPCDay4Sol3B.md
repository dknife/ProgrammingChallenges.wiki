``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <math.h>

int hanoiAgain(int x) {
	if(x==1) return 1;
	return (hanoiAgain(x-1) + ((x+1)/2)*2);
}

int main(void) {
    int nPoles;
	printf("how many poles? ");
	scanf("%d", &nPoles);
	printf("%2d poles: %d balls inserted\n", nPoles, hanoiAgain(nPoles));

}
```