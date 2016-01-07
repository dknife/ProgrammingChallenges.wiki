``` c++
// LCS
// young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <string.h>

#define MAXLENGTH 256
#define max(x,y) (((x)>(y))?(x):(y))

int value(int i, int j, int (*table)[MAXLENGTH]) {
	if( i<0 || j<0 || i>=MAXLENGTH || j>=MAXLENGTH) return 0;
	else return table[i][j];
}


int main(void) {

	char str1[MAXLENGTH];
	char str2[MAXLENGTH];
	int  table[MAXLENGTH][MAXLENGTH];

	
	scanf("%s", str1);
	scanf("%s", str2);

	int lcs=0;
	int len1 = strlen(str1);
	int len2 = strlen(str2);
	
	for(int i=0; i<len1; i++) {
		for(int j=0;j<len2; j++) {
			if(str1[i]==str2[j]) {
				table[i][j] = value(i-1,j-1, table) + 1;
			}
			else {
				table[i][j] = max(value(i-1,j,table), value(i, j-1, table));
			}
			
		}	
	}
	printf("|lcs| = %d\n", table[len1-1][len2-1]);
}

```


``` c++
// print LCS
// young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <string.h>

#define MAXLENGTH 256
#define max(x,y) (((x)>(y))?(x):(y))

int value(int i, int j, int (*table)[MAXLENGTH]) {
	if( i<0 || j<0 || i>=MAXLENGTH || j>=MAXLENGTH) return 0;
	else return table[i][j];
}


int main(void) {

	char str1[MAXLENGTH];
	char str2[MAXLENGTH];
	char LCS[MAXLENGTH];
	int  table[MAXLENGTH][MAXLENGTH];

	
	scanf("%s", str1);
	scanf("%s", str2);

	int lcs=0;
	int len1 = strlen(str1);
	int len2 = strlen(str2);
	
	for(int i=0; i<len1; i++) {
		for(int j=0;j<len2; j++) {
			if(str1[i]==str2[j]) {
				table[i][j] = value(i-1,j-1, table) + 1;
			}
			else {
				table[i][j] = max(value(i-1,j,table), value(i, j-1, table));
			}
			
		}	
	}
	printf("|lcs| = %d\n", table[len1-1][len2-1]);

	int i = len1-1;
	int j = len2-1;

	int idx = 0;
	while(i>0 || j>0) {
		while(table[i][j]==table[i-1][j]) i--;
		while(table[i][j]==table[i][j-1]) j--;
		LCS[idx++] = str1[i];
		i--; j--;
	}
	int strLen=idx;
	for(int i=0;i<idx;i++) {
		printf("%c", LCS[strLen-1-i]);
	}	printf("\n");
}
```