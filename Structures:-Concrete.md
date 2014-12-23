A list of all the concrete data structures.


LINKED LIST

FAST push: add to end
FAST pop: remove from end

DIRE shift: add to front
DIRE unshift: remove from front

SLOW peek-last: get value of end
SLOW peek-first: get value of front
SLOW count: get length

* fully persistent 

------------------------

DOUBLY-LINKED LIST

FAST push: add to end
FAST pop: remove from end

FAST shift: add to front
FAST unshift: remove from front

FAST peek-last: get value of end
FAST peek-first: get value of front
FAST count: get length

* ephemeral, mutates

------------------------

BATCHED QUEUE

FAST push: add to end
FAST pop: remove from end

FAST shift: add to front
FAST unshift: remove from front

FAST peek-last: get value of end
FAST peek-first: get value of front
SLOW count: get length

* amortized, persistent(ish)

- image: one stack upright, another next to it but upside down.

- aside: you can do anything with just two stacks -- it's turing equivalent. 
