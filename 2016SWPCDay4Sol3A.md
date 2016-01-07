``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <math.h>

bool isPerfectSquare(int x) {
	int root = int(sqrt(double(x)));
	return x== root*root;
}
int main(void) {
    int nPoles;
	int *tops;
	printf("how many poles? ");
	scanf("%d", &nPoles);
	tops = new int[nPoles];

	for(int i=0;i<nPoles;i++) tops[i] = 0;

	int curBall = 1;
	while(1) {
		bool AnyPlace=false;
		for(int i=0;i<nPoles;i++) {
			if(tops[i]==0 || isPerfectSquare(tops[i]+curBall)) {
				AnyPlace = true;
				tops[i] = curBall;
				break;
			}
		}
		if(!AnyPlace) break;
		curBall++;
	}
	printf("%d balls inserted\n", curBall-1);
	
}
```
