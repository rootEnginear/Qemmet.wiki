Using the measurement instruction is the same as using it as a gate. But the instruction itself has a different mechanic that **it will get decomposed into a single-qubit instruction and won't merge**. Basically, `m123` will get decompose into `m1m2m3`, and `m1m3` which normally would get merge into `m13` won't get merge. This is for ease of implementing the feature below:

## Specifying Bit
Normally, the instruction will measure its qubit into the bit that has the same index. For example, `m2` will measure qubit 2 into bit 2, `m12` will measure qubit 1 to bit 1 and qubit 2 to bit 2. This is good enough for most circuits, but sometimes you will need to measure into a specific bit.

In Qemmet, you can specify a target bit by using an arrow followed by bit number. For example:
```
m->1 // measure all qubits into bit 1
m1->2 // measure qubit 1 into bit 2
m12->3 // measure qubit 1 and 2 into bit 3
m 12->2 // measure qubit 12 into bit 2
m9 10->1 // measure qubit 9 and 10 into bit 1
```