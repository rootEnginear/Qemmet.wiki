A Qemmet string consists of 5 parts:

```
[quantum_register_num];[classical_register_num];<gate_string>[;[definition_string][;[options]...]]
```

- `quantum_register_num` is an integer for the number of quantum registers (qubits). It defaults to `1`.
- `classical_register_num` is an integer for the number of classical registers (bits). It defaults to `0`.
- `gate_string` is a string in the form of:
  ```
  <[control_string]<gate_name>[[[params][,[params]]...]][qubits]>...
  ```
  It defaults to `''`. For further information, please see the [gate string](https://github.com/rootEnginear/Qemmet/wiki/Gate-String) page.
- `definition_string` is a string for specifying any substitutions in `gate_string`. It defaults to `''`. For further information, please see the [definition string](https://github.com/rootEnginear/Qemmet/wiki/Definition-String) page.
- `options` is a string for specifying any options. It defaults to `''`. For further information, please see the [option string](https://github.com/rootEnginear/Qemmet/wiki/Option-String) page.

All of the parts are separated with `;`.

## Processing Pipeline
After a Qemmet string has entered the parser, the parser will transform the string as shown as below.

```mermaid
flowchart LR
    00[/qemmet_string/]

    10[[expandStringRepeatSyntax]]
    11[[expandCharRepeatSyntax]]
    12[[expandRangeSyntax]]

    20[[substituteDefinition]]
    
    30[[tokenizeGateString]]
    31[[parseGateToken]]
    39[Failsafe Mechanisms]

    99[/parsed_qemmet_object/]

    00 --> A
    subgraph A [String Preprocessor]
        10 --> 11 --> 12
    end
    A --> B
    subgraph B [Definition Substitution]
        20
    end
    B --> C
    subgraph C [Parser]
        30 --> 31 --> 39
    end
    C --> 99
```