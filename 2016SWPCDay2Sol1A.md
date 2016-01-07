``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>

#define MAXDATA 1000
#define ERROR -1000000000

struct STACK {
	int top;
	int storage[MAXDATA];
};

void initStack(STACK *stack) {
	stack->top=0;
}
bool isEmpty(STACK *stack) {
	return (stack->top)==0;
}
bool isFull(STACK *stack) {
	return (stack->top)==MAXDATA;
}

void push(STACK *stack, int data) {
	if(!isFull(stack)) stack->storage[(stack->top)++]=data;
}
int  pop(STACK *stack) {
	if(!isEmpty(stack)) return stack->storage[--(stack->top)];
	else return ERROR;
}


int main(void) {
	STACK *myStack = new STACK;
	initStack(myStack);

	push(myStack, 1);
	push(myStack, 2);
	push(myStack, 7);

	int val = pop(myStack);
	printf("popped value = %d\n", val);
	val = pop(myStack);
	printf("popped value = %d\n", val);
	val = pop(myStack);
	printf("popped value = %d\n", val);
	val = pop(myStack);
	printf("popped value = %d\n", val);
	val = pop(myStack);
	printf("popped value = %d\n", val);

	push(myStack, 100);

	val = pop(myStack);
	printf("popped value = %d\n", val);

	delete myStack;
}
```
