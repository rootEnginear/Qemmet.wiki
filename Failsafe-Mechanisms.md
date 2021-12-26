I should have realized sooner that I needed to write some tests while I was building the syntax.Apparently, there are a bunch of edge cases that cause the syntax to keep changing, which is really bad for backward compatibility. However, I have written some failsafe mechanisms to ensure that _at least_ the output is run-able.

## BitSafe
After a Qemmet string has been parsed, the parser will check if the circuit contains more registers than defined in the `quantum_register_num` and `classical_register_num` sections. If that is the case, it will return the maximum register found in the parser output. This is to avoid the translated output containing any register overflow errors. However, the shorthand single-gate notation will still take the qubits from the definition. For example, `;;h4x` will yield a result as `;;h4x1`, not `;;h4x1-4`.

This implementation can also help minimize some circuits that might contain a rarely-use register. For example, in our classic Grover's search, a normal Qemmet string of it is `4;3;x4h'ccx134h1-3x1-3ccz1-3x1-3h1-3'*2m1-3`. As you can see, the qubit 4 is rarely used, and other gates have to specify a range without it. If we instead tell the total qubits to be 3 and specify qubit 4 somewhere in the circuit, it'll still work! So we can "rephrase" the string into `3;;x4hh4'ccx134hxcczxh'*2m`, which is much shorter.

## ParamSafe
This mechanism will ensure that every gate is having a correct amount of parameters. If the gate doesn't required any, it removes them. If the parameters are not enough for the gate, it fills them with `'0'` until they are enough. If the parameters are too much, it removes the excess.

## InstructionSafe
This mechanism will prevent any instruction from having any controls on it.