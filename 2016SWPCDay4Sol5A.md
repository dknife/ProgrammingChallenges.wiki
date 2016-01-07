``` c++
// coded by young-min kang (2015)
// tongmyong university

#include <stdio.h>
#include <math.h>

struct Loc {
	int x;
	int y;
};
Loc AntOnAChessBoard(int move) {
	Loc loc;
	int sq = int(sqrt(double(move)));
	int r  = move - sq*sq;
	bool bOdd = sq%2;
	bool shortMove = r<sq+1;
	loc.x = bOdd?1:sq;
	loc.y = bOdd?sq:1;
	r = (shortMove)?r:r-sq-1;
	if(!shortMove) { loc.x = sq+1; loc.y = sq+1; }
	if( bOdd &&  shortMove) loc.x=r;
	if( bOdd && !shortMove) loc.y-=r;
	if(!bOdd &&  shortMove) loc.y=r;
	if(!bOdd && !shortMove) loc.x-=r;
	return loc;
}

int main(void) {
    int move;
	printf("how many moves did the Alice the Ant make? ");
	scanf("%d", &move);
	Loc location = AntOnAChessBoard(move);
	printf("Alice is going to be at (%d, %d)\n", location.x, location.y);	
}
```