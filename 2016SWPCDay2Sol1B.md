``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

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
};




int main(void) {
	STACK myStack;

	myStack.push(1);
	myStack.push(2);
	myStack.push(7);

	int val = myStack.pop();
	printf("popped value = %d\n", val);
	val = myStack.pop();
	printf("popped value = %d\n", val);
	val = myStack.pop();
	printf("popped value = %d\n", val);
	val = myStack.pop();
	printf("popped value = %d\n", val);
	val = myStack.pop();
	printf("popped value = %d\n", val);

	myStack.push(100);

	val = myStack.pop();
	printf("popped value = %d\n", val);
}

```