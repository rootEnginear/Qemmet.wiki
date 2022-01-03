As you known, the gate string is a required string in the form of:
```
<[control_string]<gate_name>[\[[params][,[params]]...\]][qubits]>...
```
To explain this in an easy way, let's go through examples and I'll sum up the process at the end.

## A Lone Gate
```
x
h
```
A gate is the essential part of the gate string (because it applies... gates). You can check out [the available gates and instructions](https://github.com/rootEnginear/Qemmet/wiki/Available-Gates-&-Instructions) to see every gate available.

When a lone gate doesn't have any `qubits` specified, it will expand to all qubits specified in `quantum_register_num`. So, `2;;x` will put `x` gate to the qubit 1 and 2.

## Lone Parameterized Gate
```
rx[pi]
u2[euler,]
u3[,pi/2,]
```
A lone parameterized gate acts the same as the previous example. It just have a parameter entered in a pair of brackets. If your gate requires more than one parameter, you separate them with commas. If a comma is adjacent to the other one, being the first, or the last, 0 will be filled accordingly. For example: `[]` is equal to `[0]`, `[,]` is equal to `[0,0]`, `[,,]` is equal to `[0,0,0]`. There are 2 constants supported: `pi` and `euler` (I imported them from numpy). Basic arithmetic operators which are `+`, `-`, `*`, and `/` are also allowed.

tl;dr: Numbers, spaces, `,`, `pi`, `euler`, `+`, `-`, `*`, and `/` are allowed inside `[...]`

## Controlled Gate
```
cx
ccz
cp[pi/4]
```
A lone gate can be modified to have any controls by adding `c` as a prefix. There can be an infinite amount of `c`, but when qubits are not specified, it will try to fill the gate from qubit 1 until all control including the gate have their qubit. So, `3;;ccx` will apply `ccx` gate to the qubit 1, 2, and 3 when qubit 1 and 2 are the controls and qubit 3 is the `x` gate.

## Specifying (Single-digit) Qubits
```
x13
rz[pi/4]5
ccx132
```
When specifying qubits, you have to add them after the gate (a.k.a. a suffix). By default, it treated the number as **a single-digit number packed together**. To clarify this, let's go through each example.

- Example 1 (`x13`), it will apple the `x` gate to qubit 1 and 3.
- Example 2 (`rz[pi/4]5`), it will apple the `rz[pi/4]` gate to qubit 5. Simple, right?
- Example 3 (`ccx132`), it will apply the `ccx` gate to qubit 1, 3, and 2, where qubit 1 and 3 are the controls and qubit 2 is the `x` gate. The qubits you specified for any controlled gate will start from the leftmost `c` first and then go through one by one.

With this implementation, this leads to an interesting question: How do you deal with qubit with more than 2 digits?

## Specifying (Multiple-digit) Qubits
```
tdg 12
cp[pi/8]10 2
ccz9 12 5
```
One neat feature of `qubits` section is that, if any spaces are presented, it will treat the whole part as a space-separated value. So, in example 1 (`tdg 12`), by adding one space before the qubit, it now knows that it is qubit 12, not qubit 1 and 2. In the other examples, since there are spaces presented inside, the parser know that this is a space-separated number. This is also the reason why the range syntax expand number into a space-separated number.

## Incomplete Qubits
```
ch1
ccx2
sw5
```
Oh no, your controlled gate are missing some qubits! Don't worry (or should I be worried?), if your qubits are not complete, the parser will try to fill it until all control including the gate have their qubit (just like in Controlled Gate section). When trying to fill, it will avoid current qubit available. So, in example 1 (`ch1`), it will get fill into `ch1 2`. Yet in example 2 (`ccx2`) and 3 (`sw5`), it will fill into `ccx2 1 3` and `sw5 1` accordingly.

## Combining More Gates
```
x12h
hx12
h2cx23cxh1m12cx23cz13
```
Yub, you just join them together without any spaces. Because the pattern is very specific, a simple regular expression can tokenize the string easily.

## Summary
- Add `c` in front of the gate to add controls. Eg: `cx`, `cch`
- If the gate required parameter, enter it after the gate as a comma-separated number inside a pair of brackets. Adjacent comma with other comma or bracket will be filled with 0. Eg: `p[pi]`, `cu3[euler,,pi]`
- Applying qubits:
  - Case 1: No number is entered
    - If it is a single-qubit gate, it will apply that gate to all of specified qubits in `quantum_register_num`.
    - If it is a multiple-qubit gate (maybe with a control modifier or it's a swap gate), it will apply to qubit 1 2 ....
  - Case 2: A number without any spaces is entered
    - It will be parsed as a single digit packed together. Eg: `x123` = `x1 2 3`
  - Case 3: Some spaces is entered
    - It will considered as "seperated qubits". Eg: `x12 3` means apply the `x` gate to qubit 12 and 3.

## Notes
- For ease of human counting, **the register starts from 1 by default, not 0**. However, you can change them by using [the option](https://github.com/rootEnginear/Qemmet/wiki/Qemmet-String-Options).
- Currently this is only a parser, not a syntax checker, so **please check the syntax again by yourself**.

## Examples
* `x`: Apply the X gate to all qubits.
* `x12`: Apply the X gate to qubit 1 and 2.
* `x12 10`: Apply the X gate to qubit 12 and 10.
* `x 12`: Apply the X gate to qubit 12.
* `cx`: Apply the CX gate to qubit 1 and 2, where 1 is the control and 2 is the target.
* `ccx`: Apply the CX gate to qubit 1, 2, and 3, where 1 and 2 is the control and 3 is the target.
* `cx34`: Apply the CX gate to qubit 3 and 4, where 3 is the control and 4 is the target.
* `cx 10 1`: Apply the CX gate to qubit 10 and 1, where 10 is the control and 1 is the target.
* `cccccx1-6`: Apply the CCCCCX gate from qubit 1 to 6 where qubit 1 to 5 are the controls and 6 is the target.
* `cccx12 1 11 9`: Apply the CCCX gate to qubit 12, 1, 11 and 9 where 12, 1, and 11 are the controls and 9 is the target.
* `rz[pi]1`: Apply rotation about Z gate to qubit 1 with a theta of pi
* `crz[pi]12`: Apply controlled rotation about Z gate to quantum register 1 and 2, where 1 is the control and 2 is the target with a theta of pi.
* `cu3[pi,,]34`: Apply controlled U3 gate to qubit 3 and 4, where 3 is the control and 4 is the target with values of theta, phi, and lambda of pi, 0, and 0\.
* `u2[,pi]`: Apply U2 gate to all qubits with a theta and phi of 0 and pi
* `x12h`: Apply the X gate to qubit 1 and 2, then apply the H gate to all qubits.
* `hx12`: Apply the H gate to all qubits, then apply the X gate to qubit 1 and 2.
* `'hx*2'*3`: Expand into `hxxhxxhxx`.
* `c*10x`: Expand into `ccccccccccx`. That was absurdly large multi-control X gate.
* `x2-5`: Apply the X gate from qubit 2 to 5 (`x2 3 4 5`).
* `cccx7-4`: Apply the CCCX gate from qubit 7 to 4 where qubit 7 to 5 are the controls and qubit 4 is the target (`cccx7 6 5 4`).