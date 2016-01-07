``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <stdlib.h>

#define MAXCITIES 500
#define MAXDATA 1000
#define ERROR -1000000000

class QUEUE {
    int front;
    int rear;
    int storage[MAXDATA];

    bool isEmpty() { return (front==rear); }
    bool isFull() { return ((rear+1)%MAXDATA==front); }
public:
    QUEUE() { front = 0; rear= 0; }
    void add(int data) { 
        if(!isFull()) storage[rear++]=data; 
        rear%=MAXDATA;
    }
    int remove(void) { 
        if(isEmpty()) return ERROR;
        else {
            int returnValue = storage[front]; 
            front = (front+1)%MAXDATA;
            return returnValue;
        }
    }
};


int main(void) {
    int nCities, nRoads;
    int graph[MAXCITIES][MAXCITIES];
    bool visited[MAXCITIES];
    QUEUE q;

    printf("how many cities? ");
    scanf("%d", &nCities);

    printf("how many roads are available? ");
    scanf("%d", &nRoads);


    for(int i=0;i<nCities;i++) {
        visited[i] = false;
        for(int j=0;j<nCities;j++) {
            graph[i][j] = 0;
        }
    }

    for(int i=0; i<nRoads; i++) {
        printf("input road %d (city1, city2): ", i+1);
        int city1, city2;
        scanf("%d %d", &city1, &city2);
        graph[city1][city2] = 1;
        graph[city2][city1] = 1;
    }

    // traverse
	int nVisitedCities = 0;
    q.add(0);
    while(1) {
		int curCity = q.remove();
		if(curCity==ERROR) break;
		else {
			nVisitedCities++;
			visited[curCity] = true;
			if(nVisitedCities==nCities) break;
		}

        for(int i=0; i<nCities; i++) {
            if(graph[curCity][i]==1 && !visited[i]) {
                q.add(i);
            }
        }
    }

    printf("%s\n", nVisitedCities==nCities?"OK":"Ooops");

}
```