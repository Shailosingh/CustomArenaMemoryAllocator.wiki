This allocator is an arena-based allocator. This means that when the `ShailoHeap` object is created using the constructor `ShailoHeap(size_t maxHeapCapacity)`, a contiguous block of `maxHeapCapacity` bytes will be allocated. This block of memory is where all your allocations will be made. 

`ShailoHeap` keeps track of the maximum size of the heap, the total amount of free bytes left and a list of free spaces (`FreeNode`). These 'FreeNode' objects consist of a pointer to the beginning of the space and the number of bytes in the space. When the heap is constructed, the initial contiguous block is set as the first free space in the list. As memory is allocated and freed in the heap, free spaces will be shrunk, grown, removed or even split. When there are multiple free spaces, the allocator uses the "best-fit" method to allocate memory. This means that it will choose the smallest possible free space to satisfy the requested allocation.

Now there is only one missing puzzle piece. When `ShailoHeapFree(void* blockPointer)` is called, how does the heap know how large the allocation pointed to by `blockPointer` is? Firstly, when a memory allocation is made using `ShailoHeapAlloc(size_t blockSize)`, instead of only allocating `blockSize` bytes, it will pad the allocation out and allocate `sizeof(size_t) + blockSize`. This reserves just enough memory so the heap can record the `blockSize` at the beginning of the block and then return to the user a pointer to the remaining memory for their allocation.

E.g: When the user on x64 wishes to allocate an int to the heap (4 bytes), they will call:
```
ShailoHeap heap = ShailoHeap(1000);
int* integerPointer = (int*)heap.ShailoHeapAlloc(sizeof(int));
*integerPointer = 255;
```
Under the hood, this will allocate `sizeof(size_t) + sizeof(int) = 8 + 4 = 12 bytes`

At the memory block allocated it will look like this: `04 00 00 00 00 00 00 00 | FF 00 00 00`

The first part of the memory is the number of bytes in the allocation (4 bytes) and the last part is the actual allocation. The "|" is right before the pointer that will be returned to the user.

NOTE: In the memory block example above, the bytes may appear to be in reverse. This is because both the integer and blockSize are in [Little Endian](https://chortle.ccsu.edu/assemblytutorial/Chapter-15/ass15_3.html)