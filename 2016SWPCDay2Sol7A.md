``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

#define MAXDATA 1000
#define ERROR -100000000
class Heap {
    int nData;
    int storage[MAXDATA];

    bool isEmpty() { return nData==0; }
    bool isFull() { return nData==MAXDATA;}
public:
    Heap() { nData = 0; }
    void add(int data) {
        if(isFull()) return;

        int loc = nData++;
        storage[loc] = data;
        while(loc>0) {
            int parent = (loc-1)/2;
            if(storage[loc]<storage[parent]) { 
                int t = storage[loc]; storage[loc] = storage[parent]; storage[parent] = t; 
                loc = parent;
            }
            else break;
        }
    }
    int remove(void) {
        if(isEmpty()) return ERROR;
        int ret = storage[0];
        storage[0] = storage[--nData];
        int loc = 0;
        while(loc<nData) {
            int c1 = loc*2+1;
            int c2 = loc*2+2;
            int minC;
            if(c1>=nData) break;
            else if(c2>=nData) minC = c1;
            else if(storage[c1]<storage[c2]) minC = c1;
            else minC = c2;
            if(storage[loc]>storage[minC]) {
                int t = storage[loc]; storage[loc]=storage[minC]; storage[minC]=t;
                loc = minC;
            }
            else break;
        }
        return ret;
    }
};

int main(void) {
    Heap myHeap;

	myHeap.add(1);
	myHeap.add(6);
	myHeap.add(10);
	myHeap.add(3);
	myHeap.add(2);

	printf("removed = %d\n", myHeap.remove());
	printf("removed = %d\n", myHeap.remove());
	printf("removed = %d\n", myHeap.remove());
	printf("removed = %d\n", myHeap.remove());
	printf("removed = %d\n", myHeap.remove());
	printf("removed = %d\n", myHeap.remove());

	myHeap.add(10);
	myHeap.add(5);
	myHeap.add(4);

	printf("removed = %d\n", myHeap.remove());

}
```