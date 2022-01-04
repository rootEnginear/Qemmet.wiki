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

![Processing Pipeline](https://mermaid.ink/svg/eyJjb2RlIjoiZmxvd2NoYXJ0IExSXG4gICAgMDBbL3FlbW1ldF9zdHJpbmcvXVxuXG4gICAgMTBbW2V4cGFuZFN0cmluZ1JlcGVhdFN5bnRheF1dXG4gICAgMTFbW2V4cGFuZENoYXJSZXBlYXRTeW50YXhdXVxuICAgIDEyW1tleHBhbmRSYW5nZVN5bnRheF1dXG4gICAgMTNbW2V4cGFuZE1lYXN1cmVtZW50QXJyb3dTeW50YXhdXVxuXG4gICAgMjBbW3N1YnN0aXR1dGVEZWZpbml0aW9uXV1cbiAgICBcbiAgICAzMFtbdG9rZW5pemVHYXRlU3RyaW5nXV1cbiAgICAzMVtbcGFyc2VHYXRlVG9rZW5dXVxuICAgIDM5W0ZhaWxzYWZlIE1lY2hhbmlzbXNdXG5cbiAgICA5OVsvcGFyc2VkX3FlbW1ldF9vYmplY3QvXVxuXG4gICAgMDAgLS0-IEFcbiAgICBzdWJncmFwaCBBIFtTdHJpbmcgUHJlcHJvY2Vzc29yXVxuICAgICAgICAxMCAtLT4gMTEgLS0-IDEyIC0tPiAxM1xuICAgIGVuZFxuICAgIEEgLS0-IEJcbiAgICBzdWJncmFwaCBCIFtEZWZpbml0aW9uIFN1YnN0aXR1dGlvbl1cbiAgICAgICAgMjBcbiAgICBlbmRcbiAgICBCIC0tPiBDXG4gICAgc3ViZ3JhcGggQyBbUGFyc2VyXVxuICAgICAgICAzMCAtLT4gMzEgLS0-IDM5XG4gICAgZW5kXG4gICAgQyAtLT4gOTlcbiIsIm1lcm1haWQiOnt9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9)