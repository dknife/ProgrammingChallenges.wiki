``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

#define MAXDATA 1000

int k_min(int *arr, int left, int right, int k) {
	int i,j;
	int pivot;

	do {
		i = left;
		j = right;
		pivot = arr[left];
		while(i < j) {
			while(arr[i]<=pivot && i<=right) i++;
			while(arr[j]>pivot && j>= left) j--;
			if(i<j) { int t=arr[i]; arr[i]=arr[j]; arr[j]=t; }
		} 
		arr[left]=arr[j]; arr[j]=pivot;
		if(j>k) {
			right = j-1;
		}
		else if(j<k) {
			left = j+1;
		}
	} while(j!=k);
	return j;
}



int main(void) {
	int n, k;
	int data[MAXDATA];
	printf("size: ");
	scanf("%d", &n);
	if(n>MAXDATA) { printf("too big\n"); return 0; }

	for(int i=0;i<n;i++) {
		scanf("%d", &data[i]);
	}

	printf("input k for k-min search: ");
	scanf("%d", &k);
	int idx = k_min(data, 0, n-1, k);

	printf("%d ", data[idx]);
	
}

```