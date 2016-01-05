``` c++
int partition(int a[], int left, int right) {
    int i = left;
    int j = right;
	int d = right-left+1;
	int idx = left + rand()%d;
	swap(a[left], a[idx]);
    int pivot = a[left];

    while(i < j) {
        while(a[i]<=pivot && i<=right) i++;
        while(a[j]>pivot && j>= left) j--;
		if(i<j) { swap(a[i], a[j]); }
    } 
    swap(a[left], a[j]);
    return j;
}

int k_min(int a[], int left, int right, int k) {
	
	int p = partition(a, left, right);
	if(p==k) return a[p];
	if(k<p) {
		return k_min(a, left, p-1, k);
	}
	else {
		return k_min(a, p+1, right, k);
	}
	return 0;
}
```