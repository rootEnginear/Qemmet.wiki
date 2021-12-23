A Qemmet string consists of 5 parts:

```
[quantum_register_num];[classical_register_num];<gate_string>[;[definition_string][;[options]...]]
```

- `quantum_register_num` is an optional integer for the number of quantum registers (qubits). It defaults to `1`.
- `classical_register_num` is an optional integer for the number of classical registers (bits). It defaults to `0`.
- `gate_string` is a **required** string in the form of:
  ```
  <[control_string]<gate_name>[[[params][,[params]]...]][qubits]>...
  ```
- `definition_string` is an optional string for specifying any substitutions in `gate_string`. It defaults to `''`.
- `options` is an optional string for specifying any options. It defaults to `''`.

All of the parts are separated with `;`.