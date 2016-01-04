``` c++
#include <stdio.h>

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
    int address[1000];
    int nHouse;
    printf("input data (nHouse adr1 adr2 adr3 ... adr(nHouse): ");
    scanf("%d", &nHouse);
    for(int i=0;i<nHouse;i++) {
        scanf("%d", &address[i]);
    }
    
	int idx = k_min(address, 0, nHouse-1, nHouse/2);
    // get median
    int median = address[idx];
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