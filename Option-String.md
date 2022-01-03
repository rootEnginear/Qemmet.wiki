The option string is a bit-string that also accepts other characters. Basically if it's either `0` or `1`, it will interpret as `false` and `true` accordingly. But if it's other characters, it will interpret as using default value. So, `01` will mean disable the first one and enable the second one, and `1 `&nbsp;will mean enable the first one and use the default value for the second one (because it is a space which is neither `0` nor `1`, so it will see as "use default").

Currently, there are 2 options available, which are `start_from_one` and `normalize_adjacent_gates`.

## `start_from_one`
`start_from_one` (defaults to `1`) will tell the parser to decrement the register number by one (so it's easier for human counting, 1 2 3 ...). However, if you're entering your registers start from 0, you can change this to `0`. For example:

```
;;h0cx;;0 // H gate at qubit 0, CX at qubit 0 and 1
;;h1cx;;0 // H gate at qubit 1, CX at qubit 0 and 1
```

## `normalize_adjacent_gates`
`normalize_adjacent_gates` (defaults to `1`) will look around for the same gate that is adjacent to each other and try to merge them together. Normally, writing `x1-4` as `x1-3x4` is (or should be) the same. But since the second one are separated, Qemmet will tokenize them separately and make each of them goes into a "different time-step". So this is invented to catch up with this problem. It is considered merge-able if:
- They are adjacent to each other (Eg. `x12x3` will merge into `x123`, but `x12h2x3` won't merge into `x123h2`).
- They don't have any controls.
- Their qubits don't intersect (Eg. `x12x3` will merge into `x123`, but `x12x23` *won't* merge into `x123x2`).
- Their name and parameters are the same.

Of course, if you want to disable this, you can change this bit to `0`.