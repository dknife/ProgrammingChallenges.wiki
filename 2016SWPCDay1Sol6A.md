``` c++

#include <stdio.h>
#include <string.h>

// coding and decoding array for 26 letters
static char coding[26], decoding[26];
bool matchCheck(char *known, char *input);

int main(int argc, char **argv) {
    static char knownText[] = "the quick brown fox jumps over the lazy dog";
    static char text[100][80];
    
    int numLines;
    scanf("%d", &numLines);
    fgets(text[0], 80, stdin);
    
    bool matchFound = false;
    for(int i=0;i<numLines;i++) {
        fgets(text[i], 80, stdin); 
        if(!matchFound) matchFound = matchCheck(knownText,text[i]);
    }
    
    if(!matchFound) {
        printf("No Solution"); return 0;
    }
    
    for(int i=0;i<numLines;i++) {
        for(int j=0; j<strlen(text[i]); j++) {
            putchar(decoding[text[i][j]-'a']);
        } printf("\n");
    }
}

bool matchCheck(char *known, char *input) {
    int len = strlen(input)-1; // removing one invisible character
    if(strlen(known)!=len) return false;
    
    for(int i=0; i<26; i++) { coding[i] = decoding[i] = '\0'; }
    
    for(int i=0; i<len; i++) {
        char A = known[i];
        char B = input[i];
        int IdxA = A -'a';
        int IdxB = B -'a';
        
        if(coding[IdxA]=='\0') coding[IdxA]=B;
        else if(coding[IdxA]!=B) return false;
        
        if(decoding[IdxB]=='\0') decoding[IdxB]=A;
        else if(decoding[IdxB]!=A) return false;
    }
    return true;
}

```