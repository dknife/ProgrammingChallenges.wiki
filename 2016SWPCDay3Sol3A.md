``` c++
#include <stdio.h>
#include <stdlib.h>

#define MAXCITIES 500
#define MAXDATA 1000
#define ERROR -1000000000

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
    int nCities, nRoads;
    int graph[MAXCITIES][MAXCITIES];
    bool visited[MAXCITIES];
    STACK stack;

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
    int curCity = 0;
    int nVisitedCities = 1;
    visited[curCity] = true;
    stack.push(curCity);

    while(1) {
        int linkedCity = -1;
        for(int i=0; i<nCities; i++) {
            if(graph[curCity][i]==1 && !visited[i]) {
                linkedCity = i; break;
            }
        }
        if(linkedCity==-1) {
            if(stack.pop()==ERROR) break;
            curCity = stack.atTop();
        }
        else {
            curCity = linkedCity;
            visited[curCity] = true;
            nVisitedCities++;
            if(nVisitedCities==nCities) break;
            stack.push(curCity);
        }
    }

    printf("%s\n", nVisitedCities==nCities?"OK":"Ooops");

}
```