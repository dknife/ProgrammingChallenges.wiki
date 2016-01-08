``` c++
#include <stdio.h>
#include <string.h>

#define MAXLENGTH 256
#define max(x,y) (((x)>(y))?(x):(y))

int val(int i, int j, int (*arr)[MAXLENGTH]) {
	if(i<0 || j<0) return 0;
	else return arr[i][j];
}

int main(void) {
    char str1[MAXLENGTH];
	char str2[MAXLENGTH];
	int table[MAXLENGTH][MAXLENGTH];

	while(1) {
		printf("input the 1st string: ");
		scanf("%s", str1);
		printf("input the 2nd string: ");
		scanf("%s", str2);
		
		int len1 = strlen(str1);
		int len2 = strlen(str2);
		if(len1==0||len2==0) break;

		for(int i=0;i<len1;i++) {
			for(int j=0;j<len2;j++) {
				if(str1[i]==str2[j]) {
					table[i][j] = val(i-1, j-1, table) + 1;
				}
				else {
					table[i][j] = max( val(i-1,j, table), val(i,j-1, table));
				}
			}
		}
		printf("length of the longest common subsequence = %d\n", table[len1-1][len2-1]);

		char LCS[MAXLENGTH]; int count=0;
		printf("LCS = ");
		int i=len1-1;
		int j=len2-1;
		while(i>=0 && j>=0) {
			while(table[i][j]==val(i, j-1, table)) j--;
			while(table[i][j]==val(i-1, j, table)) i--;			
			LCS[count++] = str1[i];
			i--; j--;			
		}
		for(int i=count-1;i>=0;i--) printf("%c", LCS[i]);
		printf("\n");
	}


}
```