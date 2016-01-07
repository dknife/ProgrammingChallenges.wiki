``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

#define MAXDATA 1000

int partition(int arr[], int left, int right) {
	int i = left;
	int j = right;
	int pivot = arr[left];
	while(i < j) {
		while(arr[i]<=pivot && i<=right) i++;
		while(arr[j]>pivot && j> left) j--;
		if(i<j) { int t=arr[i]; arr[i]=arr[j]; arr[j]=t; }
	} 
	arr[left]=arr[j]; arr[j]=pivot;
	return j;
}
void quickSort(int arr[], int left, int right) {
	if(left>=right) return;
	int loc = partition(arr, left, right);

	quickSort(arr, left, loc-1);
	quickSort(arr, loc+1, right);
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

	quickSort(data, 0, n-1);

	for(int i=0;i<n;i++) {
		printf("%d ", data[i]);
	}	printf("\n");
}


```