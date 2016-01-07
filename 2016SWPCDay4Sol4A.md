``` c++
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define MAXFRECKLES 100

#define min(x,y) (((x)<(y))?(x):(y))
#define max(x,y) (((x)>(y))?(x):(y))

struct Freckle {
	float x;
	float y;
};

struct Line {
    int node1;
    int node2;
    float dist;
};

int partition(Line arr[], int left, int right) {
    int i = left;
    int j = right;
    int pivot = arr[left].dist;
    while(i < j) {
        while(arr[i].dist<=pivot && i<=right) i++;
        while(arr[j].dist>pivot && j> left) j--;
        if(i<j) { Line t=arr[i]; arr[i]=arr[j]; arr[j]=t; }
    } 
    Line t=arr[left]; arr[left]=arr[j]; arr[j]=t;
    return j;
}
void quickSort(Line arr[], int left, int right) {
    if(left>=right) return;
    int loc = partition(arr, left, right);
	
    quickSort(arr, left, loc-1);
    quickSort(arr, loc+1, right);
}

float distance(Freckle i, Freckle j) {
	float dx = j.x-i.x;
	float dy = j.y-i.y;
	return sqrt(dx*dx+dy*dy);
}

int main(void) {
    int nFreckles;
	int nLines;
	Freckle freckle[MAXFRECKLES];
    Line line[MAXFRECKLES*MAXFRECKLES];
	int  group[MAXFRECKLES];
    int  curGroup=0;


    printf("how many freckles? ");
    scanf("%d", &nFreckles);
    for(int i=0;i<nFreckles;i++) {
        group[i] = 0;
		scanf("%f %f", &freckle[i].x, &freckle[i].y);
    }

	nLines=0;
    for(int i=0;i<nFreckles;i++) {
		for(int j=i+1;j<nFreckles;j++) {
			line[nLines].node1 = i;
			line[nLines].node2 = j;
			line[nLines].dist = distance(freckle[i], freckle[j]);
			nLines++;
		}
	}


    quickSort(line, 0, nLines-1);

    int nVisited = 0;
	float totalDist = 0.0;
    for(int i=0;i<nLines;i++) {
        int c1, c2;
        c1 = line[i].node1;
        c2 = line[i].node2;
        if( group[c1]==0 && group[c2]==0) {
            group[c1] = group[c2] = ++curGroup; 
            totalDist += line[i].dist;
        }
        else if( group[c1]==0 && group[c2]!=0) {
            group[c1] = group[c2];
            totalDist += line[i].dist;
        }
        else if( group[c1]!=0 && group[c2]==0) {
            group[c2] = group[c1];
            totalDist += line[i].dist;
        }
        else if( group[c1]!=group[c2] ) {
            int low = min(group[c1], group[c2]);
            int high = max(group[c1], group[c2]);
            for(int f=0; f<nFreckles; f++) {
                if(group[f]==low) group[f] = high;
            }
            totalDist += line[i].dist;
        }
    }

	printf("total distance = %f\n", totalDist);

}
```