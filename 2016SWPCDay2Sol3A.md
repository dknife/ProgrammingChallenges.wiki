``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

#define MAXDATA 1000

void bubbleSort(int arr[], int left, int right) {

	for(int i=right; i>left; i--) {
		for(int j=left; j<i; j++) {
			if(arr[j]>arr[j+1]) {
				int t = arr[j]; arr[j] = arr[j+1]; arr[j+1] = t;
			}
		}
	}
}


int main(void) {
	int n;
	int data[MAXDATA];
	printf("size: ");
	scanf("%d", &n);
	if(n>MAXDATA) { printf("too big\n"); return 0; }

	for(int i=0;i<n;i++) {
		scanf("%d", &data[i]);
	}

	bubbleSort(data, 0, n-1);

	for(int i=0;i<n;i++) {
		printf("%d ", data[i]);
	}	printf("\n");
}

```