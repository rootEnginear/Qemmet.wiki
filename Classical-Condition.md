One of the unique features of Qiskit is that you are allowed to use classical bit value as a condition for applying a certain quantum gate. Considering the quantum teleportation circuit below:

![Circuit 1 — Quantum Teleportation using Controlled Gates](https://rootenginear.github.io/Qemmet/img/teleportation_quantum.png)

In Qiskit, you can rewrite them using the classical condition:

![Circuit 2 — Quantum Teleportation using Classical Condition](https://rootenginear.github.io/Qemmet/img/teleportation_classical.png)

Quite cool, right? So how can I write them with Qemmet?

---

In Qemmet, you may attach `?<condition>` to the end of a certain gate (and qubits) to apply the condition. The `condition` part is a string of `0`, `1`, and/or `.` that corresponds to bits in the circuit. Let's go through some scenarios to make things clearer.

Example 1 — Apply the X gate, when bit 1 is `1`
```
x?1
```

Example 2 — Apply the H gate, when bit 1 is `0` and bit 2 is `1`
```
h?01
```
You can see that the leftmost bit will be the least significant bit.

Example 3 — Apply the Z gate to qubit 2, when bit 2 is `0` and bit 3 is `1`
```
z2?.01
```
You can use `.` to skip a certain bit. As stated earlier, the syntax will be the last thing of the gate string.

Example 4 — Apply the RZ gate to qubit 1 to 3 with a parameter of `pi`, when bit 3 is `1`
```
rz[pi]1-3?..1
```

Simple, right? So, quiz time! What does the gate string below does?
```
p[pi/2]9 10?1.101
```
<details>
<summary>May I see the answer?</summary>
Yes! It'll apply a phase gate (with a phase of <code>pi/2</code>) to qubit 9 and 10, when bit 1, 3, and 5 are <code>1</code> and bit 4 are <code>0</code>.
</details>

Congrats, now you know how to apply a classical condition!

## Technical Implementation of Qiskit

> "ughhh, wtf is this, help me."
> 
> — me when reading Qiskit documentation.

In OpenQASM3, the `if` condition can be use to check each bit freely (For more information, please checkout [OpenQASM 3: A broader and deeper quantum assembly language (arxiv.org), "Classical control flow" section, page 19](https://arxiv.org/pdf/2104.14722.pdf)). However, in Qiskit, you need to throw the whole classical register into the modifier `.c_if(<clreg>, <value>)`, and tell them a `value` for the condition. I was cool before I realized that "*HOLD ON, if my condition is only at bit 1 and 3 (like `1.1`), enter a value as 5 (101) won't be correct...*".

So, when translating into Qiskit, the condition will expand to every bit (as a skip), then find every condition possible (permutation). If you check the [playground page](https://rootenginear.github.io/Qemmet/), the quantum teleportation with classical condition will yield the following code:

```python3
# Skip unnecessary things ¯\_(ツ)_/¯

qc.x(2).c_if(cr, 2)
qc.x(2).c_if(cr, 3)
qc.z(2).c_if(cr, 1)
qc.z(2).c_if(cr, 3)
```

If you see the input, you'll see that that part is `x3?.1z3?1`. Now, since we are translating into Qiskit here, it get normalized into `x3?.1 z3?1.`, which will expand into `x3?01 x3?11 z3?10 z3?11` (Hence, producing 4 lines of code. Also, don't forget that in Qemmet the LSB is on the left). This is fine with few bits, however, when the classical register gets bigger, the condition will expand exponentially. So, maybe until the technology and the library itself gets more magic, then this will be possible.