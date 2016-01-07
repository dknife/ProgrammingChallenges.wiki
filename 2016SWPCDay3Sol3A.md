``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <stdlib.h>

#define MAXDATA 10000
#define MAXCITIES 200
#define ERROR -10000000
void swap(int &a, int &b) { int t=a; a=b; b=t; }

class STACK {
    int top;
    int storage[MAXDATA];

    bool isEmpty() { return (top==0); }
    bool isFull() { return (top==MAXDATA); }
public:
    STACK() { top = 0; }
    void push(int data) { 
        if(!isFull()) storage[top++]=data; 
    }
    int pop(void) { 
        if(!isEmpty()) return storage[--top]; 
        return ERROR; 
    }
    int atTop(void) {
        if(!isEmpty()) return storage[top-1]; 
        return ERROR; 
    }
};

int main(void) {
	int nCities;
	int nRoads;
	int graph[MAXCITIES][MAXCITIES];
	bool visited[MAXCITIES];

	printf("how many cities? ");
	scanf("%d", &nCities);
	printf("how many roads? ");
	scanf("%d", &nRoads);

	for(int i=0;i<nCities;i++) {
		visited[i] = false;
		for(int j=0;j<nCities;j++) {
			graph[i][j] = 0;
		}
	}
	for(int i=0;i<nRoads;i++) {
		int city1, city2;
		printf("input road %d :", i+1);
		scanf("%d %d", &city1, &city2);
		graph[city1][city2] = 1;
		graph[city2][city1] = 1;
	}

	STACK stack;

	// dfs graph traversal
	int nVisited = 1;
	visited[0] = true;
	stack.push(0);
	while(1) {
		int linkedCity = -1;
		int atTop = stack.atTop();
		for(int i=0;i<nCities;i++) {
			if( graph[atTop][i]==1 && !visited[i] ) {
				linkedCity = i;
				break;
			}
		}
		if( linkedCity == -1) {
			stack.pop();
			if(stack.atTop()==ERROR) break;
		}
		else {
			stack.push(linkedCity);
			visited[linkedCity] = true;
			nVisited++;
			if(nVisited==nCities) break;
		}
	}
	printf("nVisited = %d\n", nVisited);

}
```