Currently, there is only one option available which is `startFromOne` which defaults to `1` (`true`). However, if you're entering your circuit start from 0, you can change this to `0`. For example:

```
;;h0cx;;0 // H gate at qubit 0, CX at qubit 0 and 1
;;h1cx;;0 // H gate at qubit 1, CX at qubit 0 and 1
```