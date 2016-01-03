``` c++
#include <stdio.h>


int main(int argc, char **argv) {
    unsigned int n;
    int prev; int cur;
    unsigned int diff[3000];
    printf("input your sequence (n a1 a2 ... an): ");
    scanf("%u", &n);
    scanf("%d", &prev);
    
    for(int i=1;i<=n-1;i++) diff[i] = 0;
    
    for(int i=1;i<n;i++) {
        scanf("%d", &cur);
        int difference = cur-prev;
        if(difference<0) difference*=-1;
        if(difference<1 || difference>n-1) { printf("Not Jolly\n"); return 0; }
        if(diff[difference]==0) diff[difference] = 1;
        else { printf("Not Jolly\n", difference); return 0; }
        prev = cur;
    }
    printf("Jolly\n");
}
```