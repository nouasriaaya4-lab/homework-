# homework-
#include <stdio.h>

void merge(int a[], int l, int m, int r){
    int i=l, j=m+1, k=l, t[50];

    while(i<=m && j<=r){
        if(a[i] < a[j]) t[k++] = a[i++];
        else t[k++] = a[j++];
    }

    while(i<=m) t[k++] = a[i++];
    while(j<=r) t[k++] = a[j++];

    for(i=l;i<=r;i++)
        a[i] = t[i];
}

void mergeSort(int a[], int l, int r){
    if(l<r){
        int m=(l+r)/2;
        mergeSort(a,l,m);     
        mergeSort(a,m+1,r);   
        merge(a,l,m,r);       
    }
}

int main(){
    int a[]={8,3,5,2};
    int n=4,i;

    mergeSort(a,0,n-1);

    for(i=0;i<n;i++)
        printf("%d ",a[i]);

    return 0;
}
