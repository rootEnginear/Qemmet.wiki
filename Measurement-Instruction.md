Using the measurement instruction is the same as using it as a gate. But the instruction itself has a different mechanic that **it will get decomposed into a single-qubit instruction and won't merge**. Basically, `m123` will get decompose into `m1m2m3`, and `m1m3` which normally would get merge into `m13` won't get merge. This is for ease of implementing features below:

## Specifying the Bit
Normally, the instruction will measure its qubit into the bit that has the same index. For example, `m2` will measure qubit 2 into bit 2, `m12` will measure qubit 1 to bit 1 and qubit 2 to bit 2. This is doable for most circuits, but sometimes you will need to measure into a specific bit.

In Qemmet, you can specify a target bit as a parameter for the instruction. However, you can only have 1 target bit. For example:
```
m[1] // measure all qubits into bit 1
m[2]1 // measure qubit 1 into bit 2
m[3]12 // measure qubit 1 and 2 into bit 3
m[2] 12 // measure qubit 12 into bit 2
m[1]9 10 // measure qubit 9 and 10 into bit 1
```
This syntax is actually very simple to implement and really effective. However, while discussing this with my friend, I personally hate that we have to think "backward" for entering the instruction. Qemmet at its core has been carefully design to flow with how one perceive and read a quantum circuit; this is a `cx` gate, it has no parameters, and it is at the qubit `1` and `2`. It will be very strange to think about the instruction as "measure _**to**_ bit 1 _**from**_ qubit 2" with a weird syntax of `m[1]2`.

So I code (yet) another string preprocessor.

## Measurement Arrow Syntax
The measurement arrow syntax will transform a pattern `m<qubits>-><bit>` into `m[bit]qubits` automatically; amazing, right? Instead of writing `m[1]2`, you can now write that as `m2->1`. With this syntax, you can keep your mental thinking as "measure _**from**_ qubit 2 _**to**_ bit 1" with no flow interruption. Let's rewrite above example into this syntax.
```
m->1
m1->2
m12->3
m 12->2
m9 10->1
```