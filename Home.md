Welcome to the basic wiki!
`하하`
# 힙(최소힙/ 최대힙)
**힙이란?**\
최소값이나 최대값을 빠르게 찾기 위해 고안된 완전이진트리를 기본으로 한 자료구조
***
최소힙 : 작은 값을 항상 위의 노드에 있게 하는 힙. 트리의 루트에는 최소값이 온다.\
최대힙 : 큰 값을 항상 위의 노드에 있게 하는 힙. 트리의 루트에는 최대값이 온다.\
\
간단하게 생각해보자 최소나 최대값을 찾기 위해 고안되었으므로, 숫자를 넣는 것과 숫자를 빼는 것(최소나 최대값 찾기)이 구현되야한다.

`class Solution {
    static int currentSize=0;

    public static void main(String[] args) throws Exception{

        int[] heap = new int[(int)(Math.pow(2,4))];
        long s = System.currentTimeMillis();
        insert(heap,3);
        insert(heap,4);
        insert(heap,1);
        insert(heap,2);
        insert(heap,6);
        insert(heap,5);
        insert(heap,7);
        insert(heap,13);
        insert(heap,12);
        insert(heap,11);
        insert(heap,10);
        insert(heap,9);
        insert(heap,18);
        insert(heap,16);

        delete(heap);
        delete(heap);
        delete(heap);
        delete(heap);
        delete(heap);
        delete(heap);
        delete(heap);
        delete(heap);

        long e = System.currentTimeMillis();
        System.out.println(e-s);
        System.out.println(heap[1]+" " +currentSize);




    }
    public static void insert(int[] heap, int data){
        heap[++currentSize]= data;
        int i = currentSize;
        while(heap[i]>heap[i/2] && i>1){
            swap(heap,i,i/2);
            i=i/2;
        }
    }
    public static int delete(int[] heap){
        if(currentSize==0) return 0;

        int i = 1;
        int root = heap[i];
        heap[i] = heap[currentSize];
        heap[currentSize--] = 0;


        int bigChild = 0;
        int left = heap[2*i];
        int right = heap[2*i+1];

        bigChild = left>right? 2*i: 2*i+1;

        while(heap[i]<heap[bigChild]) {
            swap(heap, i, bigChild);
            i = bigChild;

            left = heap[2*i];
            right = heap[2*i+1];

            bigChild = left>right? 2*i: 2*i+1;
        }

        return root;
    }

    public static void swap(int[] heap, int p, int c){
        int tmp = heap[p];
        heap[p] = heap[c];
        heap[c] = tmp;
    }

}
`


참조
youtube- 엔지니어대한민국/ [자료구조 알고리즘] Binary Heaps (Min-Heaps and Max-Heaps) 2017.12.27

그러면 될겁니다
**몰랐을까**
_이렇군요_
`힘내자는 말은 안합니다`
* 잘해
* 보고
1. 포기말고
2. 끝까지
> 해냅시다

