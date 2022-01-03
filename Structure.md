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
  For further information, please see the [gate string](https://github.com/rootEnginear/Qemmet/wiki/Gate-String) page.
- `definition_string` is an optional string for specifying any substitutions in `gate_string`. It defaults to `''`. For further information, please see the [definition string](https://github.com/rootEnginear/Qemmet/wiki/Definition-String) page.
- `options` is an optional string for specifying any options. It defaults to `''`. For further information, please see the [option string](https://github.com/rootEnginear/Qemmet/wiki/Option-String) page.

All of the parts are separated with `;`.

## Processing Pipeline
After a Qemmet string has entered the parser, the parser will transform the string as shown as below.

![Processing Pipeline](https://mermaid.ink/svg/eyJjb2RlIjoiZmxvd2NoYXJ0IExSXG4gICAgMDBbL3FlbW1ldF9zdHJpbmcvXVxuXG4gICAgMTBbW2V4cGFuZFN0cmluZ1JlcGVhdFN5bnRheF1dXG4gICAgMTFbW2V4cGFuZENoYXJSZXBlYXRTeW50YXhdXVxuICAgIDEyW1tleHBhbmRSYW5nZVN5bnRheF1dXG5cbiAgICAyMFtbc3Vic3RpdHV0ZURlZmluaXRpb25dXVxuICAgIFxuICAgIDMwW1t0b2tlbml6ZUdhdGVTdHJpbmddXVxuICAgIDMxW1twYXJzZUdhdGVUb2tlbl1dXG4gICAgMzlbRmFpbHNhZmUgTWVjaGFuaXNtc11cblxuICAgIDk5Wy9wYXJzZWRfcWVtbWV0X29iamVjdC9dXG5cbiAgICAxMTBbW2dldFFBU01TdHJpbmddXVxuICAgIDExMVsvUUFTTV9zdHJpbmcvXVxuXG4gICAgMTIwW1tnZXRRaXNraXRTdHJpbmddXVxuICAgIDEyMVsvUWlza2l0X3N0cmluZy9dXG5cbiAgICAwMCAtLT4gQVxuICAgIHN1YmdyYXBoIEEgW1N0cmluZyBQcmVwcm9jZXNzb3JdXG4gICAgICAgIDEwIC0tPiAxMSAtLT4gMTJcbiAgICBlbmRcbiAgICBBIC0tPiBCXG4gICAgc3ViZ3JhcGggQiBbRGVmaW5pdGlvbiBTdWJzdGl0dXRpb25dXG4gICAgICAgIDIwXG4gICAgZW5kXG4gICAgQiAtLT4gQ1xuICAgIHN1YmdyYXBoIEMgW1BhcnNlcl1cbiAgICAgICAgMzAgLS0-IDMxIC0tPiAzOVxuICAgIGVuZFxuICAgIEMgLS0-IDk5XG4gICAgXG4gICAgOTkgLS0-IDExMFxuICAgIDk5IC0tPiAxMjBcblxuICAgIHN1YmdyYXBoIEQgW1RyYW5zbGF0b3JdXG4gICAgICAgIDExMFxuICAgICAgICAxMjBcbiAgICBlbmRcblxuICAgIDExMCAtLT4gMTExXG4gICAgMTIwIC0tPiAxMjEiLCJtZXJtYWlkIjp7fSwidXBkYXRlRWRpdG9yIjpmYWxzZSwiYXV0b1N5bmMiOnRydWUsInVwZGF0ZURpYWdyYW0iOmZhbHNlfQ)