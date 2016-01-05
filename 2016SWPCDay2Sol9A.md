``` c++
#include <stdio.h>
#include <math.h>

int main(void) {
	unsigned int nLights;
	while(1) {
		printf("input the number of lights: ");
		scanf("%u", &nLights);
		if(nLights==0) return 0;
		
		// on or off
		int root=sqrt((double)nLights);
		printf("light %u is %s.\n", nLights, (root*root==nLights)?"on":"off");
	}
	
}
```