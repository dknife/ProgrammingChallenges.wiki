``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

#define MAXDATA 1000
#define ERROR -1000000000

struct QUEUE {
	int front;
	int rear;
	int storage[MAXDATA];
};

void initQueue(QUEUE *q) {
	q->front = q->rear = 0;
}

bool isEmpty(QUEUE *q) { 
	return (q->front==q->rear); 
}

bool isFull(QUEUE *q) { 
	return ((q->rear+1)%MAXDATA==q->front); 
}


void add(QUEUE *q, int data) { 
	if(!isFull(q)) q->storage[q->rear++]=data; 
	q->rear%=MAXDATA;
}
int remove(QUEUE *q) { 
	if(isEmpty(q)) return ERROR;
	else {
		int returnValue = q->storage[q->front]; 
		q->front = (q->front+1)%MAXDATA;
		return returnValue;
	}
}



int main(void) {
	QUEUE *queue = new QUEUE;
	initQueue(queue);

	int val;
	add(queue,1);
	add(queue,2);
	val = remove(queue);
	printf("removed %d\n", val);
	val = remove(queue);
	printf("removed %d\n", val);
	val = remove(queue);
	printf("removed %d\n", val);
	add(queue,3);
	add(queue,4);
	add(queue,5);
	val = remove(queue);
	printf("removed %d\n", val);
	val = remove(queue);
	printf("removed %d\n", val);
	val = remove(queue);
	printf("removed %d\n", val);

	delete queue;
}
```
