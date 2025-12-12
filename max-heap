package main

import (
	"fmt"
)

type Heap struct {
	Heap []int
}

func (heap *Heap) Heapify(index, count int) {
	parent := index
	leftchild := 1 + (2 * index)
	rightchild := 2 + (index * 2)
	if leftchild < count && heap.Heap[parent] < heap.Heap[leftchild] {
		parent = leftchild
	}
	if rightchild < count && heap.Heap[parent] < heap.Heap[rightchild] {
		parent = rightchild
	}
	if parent != index {
		replace := heap.Heap[parent]
		heap.Heap[parent] = heap.Heap[index]
		heap.Heap[index] = replace
		heap.Heapify(parent, count)
	}
	return
}

func (heap *Heap) MakeMaxheap() {
	for i := (len(heap.Heap) / 2) - 1; i >= 0; i-- {
		heap.Heapify(i, len(heap.Heap))
	}
	return
}

func (heap *Heap) addElement(data int) {
	heap.Heap = append(heap.Heap, data)
	heap.MakeMaxheap()
	return
}

func (heap *Heap) sortSlice() []int {
	var slice1 []int
	for len(heap.Heap) > 0 {
		slice1 = append(slice1, heap.Heap[0])
		heap.Heap[0] = heap.Heap[len(heap.Heap)-1]
		heap.Heap = heap.Heap[:len(heap.Heap)-1]
		heap.MakeMaxheap()
	}
	return slice1
}

func main() {
	heap := Heap{Heap: []int{1, 2, 3, 7, 19, 17, 25, 36, 100}}
	heap.MakeMaxheap()
	fmt.Println(heap.Heap)
	heap.addElement(25)
	fmt.Println(heap.Heap)
	fmt.Println(heap.sortSlice())
}
