``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <stdlib.h>

#define MAXCITIES 1000
#define MAXROADS 10000
#define MAXDATA 1000
#define ERROR -1000000000

#define min(x,y) (((x)<(y))?(x):(y))
#define max(x,y) (((x)>(y))?(x):(y))

struct ROAD {
	int city1;
	int city2;
	int risk;
};

int partition(ROAD arr[], int left, int right) {
	int i = left;
	int j = right;
	int pivot = arr[left].risk;
	while(i < j) {
		while(arr[i].risk<=pivot && i<=right) i++;
		while(arr[j].risk>pivot && j> left) j--;
		if(i<j) { ROAD t=arr[i]; arr[i]=arr[j]; arr[j]=t; }
	} 
	ROAD t=arr[left]; arr[left]=arr[j]; arr[j]=t;
	return j;
}
void quickSort(ROAD arr[], int left, int right) {
	if(left>=right) return;
	int loc = partition(arr, left, right);

	quickSort(arr, left, loc-1);
	quickSort(arr, loc+1, right);
}

int main(void) {
    int nCities, nRoads;

    int group[MAXCITIES];
	int  curGroup=0;
	ROAD road[MAXROADS]; 


    printf("how many cities? ");
    scanf("%d", &nCities);
	for(int i=0;i<nCities;i++) {
        group[i] = 0;
    }

    printf("how many roads are available? ");
    scanf("%d", &nRoads);


    for(int i=0; i<nRoads; i++) {
        printf("input road %d (city1, city2 risk): ", i+1);
        int city1, city2, risk;
        scanf("%d %d %d", &road[i].city1, &road[i].city2, &road[i].risk);
    }

	quickSort(road, 0, nRoads-1);
	int nEdgeSelected= 0;
	for(int i=0;i<nRoads;i++) {
		int c1, c2;
		c1 = road[i].city1;
		c2 = road[i].city2;
		if( group[c1]==0 && group[c2]==0) {
			group[c1] = group[c2] = ++curGroup; 
			printf("(%d %d) %d\n", c1, c2, road[i].risk);
			nEdgeSelected++;
		}
		else if( group[c1]==0 && group[c2]!=0) {
			group[c1] = group[c2];
			printf("(%d %d) %d\n", c1, c2, road[i].risk);
			nEdgeSelected++;
		}
		else if( group[c1]!=0 && group[c2]==0) {
			group[c2] = group[c1];
			printf("(%d %d) %d\n", c1, c2, road[i].risk);
			nEdgeSelected++;
		}
		else if( group[c1]!=group[c2] ) {
			int low = min(group[c1], group[c2]);
			int high = max(group[c1], group[c2]);
			for(int city=0; city<nCities; city++) {
				if(group[city]==low) group[city] = high;
			}
			printf("(%d %d) %d\n", c1, c2, road[i].risk);
			nEdgeSelected++;
		}
		if(nEdgeSelected==nCities-1) break;
	}

}
```