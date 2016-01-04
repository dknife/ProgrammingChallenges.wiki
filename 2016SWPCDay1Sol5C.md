``` c++
#include <stdio.h>
#define abs(x) ((x)<0? (-(x)):(x))

int main(int argc, char **argv) {
    unsigned int n;
    int prev; int cur;
    unsigned int *diff;
    printf("input your sequence (n a1 a2 ... an): ");
    scanf("%u %d", &n, &prev);
    diff = new unsigned int[n-1];

    for(int i=0;i<n;i++) diff[i] = 0;
    for(int i=0;i<n-1;i++) {
        scanf("%d", &cur);
        int difference = abs(cur-prev);
        if(difference<1 || difference>n-1) { printf("Not Jolly\n"); delete[] diff; return 0; }
        if(diff[difference-1]==0) diff[difference-1] = 1;
        else { printf("Not Jolly\n", difference); delete[] diff; return 0; }
        prev = cur;
    }
    printf("Jolly\n");

    delete[] diff;
}

```