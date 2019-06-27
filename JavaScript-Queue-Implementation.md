In this article, we are going to create our own class to represent a Queue in JavaScript.

# The queue data structure
A queue is an ordered collection of items that follows the FIFO (First In First Out), also known as the first-come-first-served principle. The addition of new elements in a queue is at the tail, and the removal is from the front. The newest element added to the queue must wait at the end of the queue.

The most popular example of a queue in real life is the typical line that we form from time to time. We have lines for movies, the cafeteria, and a checkout line at a grocery store among other examples. The first person that is in the line is the first one that will be attended to.

# Queue Implementation Overview
We are now going to create our own class to represent a queue. First, we need a data structure that will store the elements of the queue. We can use an array to do it:
```javascript
let items = [];
```
Next, we need to declare the methods available for a queue:

* enqueue(element(s)): This adds a new item (or several items) at the back of the queue.
* dequeue(): This removes the first item from the queue (the item that is in the front of the queue). It also returns the removed element.
* front(): This returns the first element from the queue, the first one added, and the first one that will be removed from the queue. 
* isEmpty(): This returns true if the queue does not contain any elements, and false if the queue is bigger than 0.
* size(): This returns the number of elements the queue contains. It is similar to the length property of the array.

## Enqueue elements to the queue
```javascript
 enqueue(element) {
        this.items[this.count] = element;
        this.count++;
    }
```
## Dequeue elements from the queue
```javascript
 dequeue() {
        if (this.isEmpty()) {
            return undefined;
        }
        const result = this.items[this.lowestCount];
        delete this.items[this.lowestCount];
        this.lowestCount++;
        return result;
    }
```
## Peeking the element from the front of the queue
```javascript
peek() {
        if (this.isEmpty()) {
            return undefined;
        }
        return this.items[this.lowestCount];
    }

```
## Verifying if the queue is empty
```javascript
isEmpty() {
        return this.size() === 0;
    }
```

# Queue Implementation in JavaScript
```javascript
// @ts-check

class Queue {
    constructor() {
        this.count = 0;
        this.lowestCount = 0;
        this.items = {};
    }

    enqueue(element) {
        this.items[this.count] = element;
        this.count++;
    }

    dequeue() {
        if (this.isEmpty()) {
            return undefined;
        }
        const result = this.items[this.lowestCount];
        delete this.items[this.lowestCount];
        this.lowestCount++;
        return result;
    }

    peek() {
        if (this.isEmpty()) {
            return undefined;
        }
        return this.items[this.lowestCount];
    }

    isEmpty() {
        return this.size() === 0;
    }

    clear() {
        this.items = {};
        this.count = 0;
        this.lowestCount = 0;
    }

    size() {
        return this.count - this.lowestCount;
    }

    toString() {
        if (this.isEmpty()) {
            return '';
        }
        let objString = `${this.items[this.lowestCount]}`;
        for (let i = this.lowestCount + 1; i < this.count; i++) {
            objString = `${objString},${this.items[i]}`;
        }
        return objString;
    }
}
```
## Using Queue
```
const queue = new Queue();
console.log(queue.isEmpty()); // outputs true
queue.enqueue('Ramesh');
queue.enqueue('Tony');
console.log(queue.toString()); // Ramesh,Tony
queue.enqueue('Cuise');
console.log(queue.toString()); // Ramesh,Tony,Cuise
console.log(queue.size()); // outputs 3
console.log(queue.isEmpty()); // outputs false
queue.dequeue(); // remove Ramesh
queue.dequeue(); // remove Tony
console.log(queue.toString()); // Cuise
```
## Output
```
true
Ramesh,Tony
Ramesh,Tony,Cuise
3
false
Cuise
```