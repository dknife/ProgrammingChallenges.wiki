``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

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
    QUEUE queue;
    int val;
    queue.add(1);
    queue.add(2);
    val = queue.remove();
    printf("removed %d\n", val);
    val = queue.remove();
    printf("removed %d\n", val);
    val = queue.remove();
    printf("removed %d\n", val);
    queue.add(3);
    queue.add(4);
    queue.add(6);
    val = queue.remove();
    printf("removed %d\n", val);
    val = queue.remove();
    printf("removed %d\n", val);
    val = queue.remove();
    printf("removed %d\n", val);
}
```