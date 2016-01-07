``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <stdlib.h>

#define MAXDATA 100000
void swap(int &x, int &y) { int t=x; x=y; y=t; }

void bubble(int a[], int left, int right);
void bubbleSort(int a[], int left, int right);

int partition(int a[], int left, int right) {
    int i = left;
    int j = right;
	int d = right-left+1;
	int idx = left + rand()%d;
	swap(a[left], a[idx]);
    int pivot = a[left];

    while(i < j) {
        while(a[i]<=pivot && i<=right) i++;
        while(a[j]>pivot && j> left) j--;
		if(i<j) { swap(a[i], a[j]); }
    } 
    swap(a[left], a[j]);
    return j;
}

void qSort(int a[], int left, int right) {
	
	if(left>=right) return;
	int pivotPosition = partition(a, left, right);
	qSort(a, left, pivotPosition-1);
	qSort(a, pivotPosition+1, right);
}

int main() {
	int n;
	int a1[MAXDATA];
	int a2[MAXDATA];

	printf("how many elements? ");
	scanf("%d", &n);
	for(int i=0;i<n;i++) {
		int v = rand()%MAXDATA;
		a1[i] = a2[i] = i;
	}

	printf("bubbleSort started\n");
	bubbleSort(a1, 0, n-1);
	printf("bubbleSort ended\n");
	printf("quickSort started\n");
	qSort(a2, 0, n-1);
	printf("quickSort ended\n");
	

}


void bubble(int a[], int left, int right) {
	for(int i=left; i<right; i++) {
		if(a[i] > a[i+1] ) {
			swap(a[i], a[i+1]);
		}
	}
}
void bubbleSort(int a[], int left, int right) {
	for(int i=right; i>left; i--) bubble(a, 0, i);
}
```