``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

#define MAXDATA 1000
#define swap(x,y) {x^=y;y^=x;x^=y;}

// move the maximum element to the rightmost position
void bubble(int arr[], int left, int right) {
	for(int i=left; i<right; i++) {
		if(arr[i]>arr[i+1]) swap(arr[i], arr[i+1]);
	}
}

void bubbleSort(int arr[], int left, int right) {
    for(int i=right; i>left; i--) {
        bubble(arr, left, i);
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
    }   printf("\n");
}

```