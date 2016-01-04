``` c++
#include <stdio.h>
int main(void) {
	int address[1000];
	int nHouse;
	printf("input data (nHouse adr1 adr2 adr3 ... adr(nHouse): ");
	scanf("%d", &nHouse);
	for(int i=0;i<nHouse;i++) {
		scanf("%d", &address[i]);
	}
	// simple sort
	for(int i=nHouse-1; i>0; i--) {
		for(int j=0; j<i; j++) {
			if(address[j]>address[j+1]) {
				//swap two elements
				int t = address[j];
				address[j] = address[j+1];
				address[j+1] = t;
			}
		}
	}
	// get median
	int median = address[nHouse/2];
	// compute distance
	int distance = 0;
	for(int i=0; i<nHouse;i++) {
		int d = address[i] - median;
		if(d<0) d=-d;
		distance += d;
	}
	printf("%d\n", distance);
}
```