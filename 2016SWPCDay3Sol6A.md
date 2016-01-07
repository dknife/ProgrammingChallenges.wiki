``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAXDATA 10000

void swap(int &a, int &b) { int t=a; a=b; b=t; }
int partition(int arr[], int left, int right) {
    int i = left;
    int j = right;
    int pivot = arr[left];
    while(i < j) {
        while(arr[i]<=pivot && i<=right) i++;
        while(arr[j]>pivot && j>= left) j--;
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
	int nNames;
	char names[MAXDATA][80];
	int  yertleStack[MAXDATA];
	
	printf("how many persons? ");
	scanf("%d", &nNames);
	
	for(int i=0;i<nNames;i++) {
		scanf("%s", names[i]);
	}

	for(int i=0;i<nNames;i++) {
		char inputName[80];
		scanf("%s", inputName);
		int j=0;
		for(j=0;j<nNames;j++) {
			if(strcmp(names[j], inputName)==0) {
				yertleStack[i] = j;
				break;
			}
		}
		if(j>=nNames) { printf("error\n"); return 0; }
	}


	int temp[MAXDATA];
	int curVal = nNames-1;
	int idx = nNames-1;
	while(curVal!=0) {
		while(yertleStack[idx]!=curVal) {
			idx--;
		}
		int nBetween = curVal-idx;
		if(nBetween>0) {
			for(int i=0;i<nBetween;i++) {
				temp[i]=yertleStack[i+idx+1];
			}
			quickSort(temp,0,nBetween-1);
			for(int i=idx;i>=0;i--) {
				yertleStack[i+nBetween] = yertleStack[i];
			}
			for(int i=0;i<nBetween;i++) {
				yertleStack[i]=temp[i];
			}
			for(int i=nBetween-1;i>=0;i--) {
				printf("move: %s\n",names[temp[i]]);
			}
		}
		curVal--;
		idx=curVal;
	}
	printf("\n");
}





```